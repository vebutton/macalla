# Macalla — Build Notes

How the desktop app gets built from source on this Apple Silicon Mac, and the snags hit
along the way. Upstream's own instructions are in `CONTRIBUTING.md` and `AGENTS.md`; this
file only records what differs or what they leave out.

## Toolchain, sandboxed to this repo

The machine is shared with other projects, so nothing Macalla needs is put on the global
PATH. A local-only direnv `.envrc` (excluded from git) adds it while inside the repo:

| Tool | Source | How it's scoped |
|---|---|---|
| Rust 1.94.0 | Homebrew `rustup` (keg-only), honours `rust-toolchain.toml` | `.envrc` puts `/opt/homebrew/opt/rustup/bin` first; Homebrew `rust` stays the default elsewhere |
| cmake | Homebrew `cmake`, then `brew unlink cmake` | `.envrc` adds `/opt/homebrew/opt/cmake/bin` |
| process-compose | Release binary from GitHub, checksum verified | Lives in local-only `.tools/bin`, added by `.envrc` |
| pnpm | Homebrew `pnpm` (global) | Reads `packageManager` and runs 11.1.1 here |
| direnv | Homebrew `direnv` + `eval "$(direnv hook zsh)"` last in `~/.zshrc` | Inert outside folders with an allowed `.envrc` |

`.envrc` also sets `TURBO_TELEMETRY_DISABLED=1`. After any edit to `.envrc`, run
`direnv allow .`; direnv blocks a changed file until it is re-approved.

Non-interactive shells (e.g. an agent's shell) don't run the direnv hook. Use
`direnv exec . <command>` there.

### How the scoping works (linked vs unlinked)
Homebrew installs each tool into a versioned folder (`/opt/homebrew/Cellar/<name>/<ver>`)
that isn't on PATH. "Linked" means Homebrew has also put a shortcut (symlink) in
`/opt/homebrew/bin`, which is on PATH, so every shell finds the tool. "Unlinked" means
that shortcut is gone and the tool is still installed. Homebrew also keeps a
version-independent shortcut `/opt/homebrew/opt/<name>` for every installed tool, linked
or not, and moves it on each upgrade. `.envrc` puts those `opt` folders on PATH, so
upgrades never break Macalla's lookup.

### Side effects to watch
- direnv pulls in Homebrew `bash` as a dependency. It was unlinked (`brew unlink bash`) so
  `/usr/bin/env bash` still finds macOS's `/bin/bash`; direnv calls its own bash by full
  path.
- **`brew upgrade` and re-linking** (checked in Homebrew 7.0.15's source, 2026-11-19):
  - Upgrading a tool directly (`brew upgrade cmake`, or a bare `brew upgrade`) keeps its
    link state. Unlinked stays unlinked.
  - Upgrading a tool *as a dependency* of something else (e.g. a direnv upgrade pulling a
    newer bash) only keeps the link state if it was linked. An unlinked dependency
    gets re-linked.
  - A re-link isn't a breakage: bash 5 or cmake just becomes visible outside the repo.
    Macalla is unaffected. The real risk is a cmake *version* change breaking a `-sys`
    crate rebuild, which fails loudly.
  - Check after a broad upgrade, run from outside the repo (prints nothing if all is
    well):
    `ls /opt/homebrew/bin/bash /opt/homebrew/bin/cmake 2>/dev/null && brew unlink bash cmake`
  - Claude Code is the cask `claude-code@latest`, with no formula dependencies:
    `brew upgrade claude-code@latest` touches nothing else.
- Never hand-link a tool into `/opt/homebrew/bin`. A stray `rustup` symlink pointing
  straight at `Cellar/rustup/1.29.2` was found and removed on 2026-11-19: Homebrew's
  post-upgrade cleanup would have deleted its target and left it pointing at nothing.
  Global `cargo`/`rustc` come from Homebrew `rust`, which is unrelated.
- `pnpm install` downloads a headless Chrome to `~/.cache/puppeteer` (a dev dependency's
  postinstall), and pnpm keeps its package store in `~/Library/pnpm`.

## Running

```sh
pnpm install --frozen-lockfile
pnpm dev:desktop
```

Logs: `.process-compose/desktop/desktop.log` (JSON lines; process-compose labels
everything on stderr as `"level":"error"`, including Cargo progress, so grep the
message text, not the level). First full Rust build: ~1,800 crates.

## Snags and fixes

### cmake missing
`knf-rs-sys` (and `whisper-rs-sys`) build bundled C++ with CMake. Upstream's docs don't
list it as a prerequisite. Fix: cmake as above.

### Swift Package Manager and the keychain prompt
The Soniqo build script (`crates/transcribe-soniqo/build.rs`) runs
`swift package resolve`. SwiftPM looks in the macOS keychain for `github.com`
credentials before downloading the prebuilt `SpeechCore.xcframework`, which triggers a
"swift-package wants to use your confidential information" prompt. Clicking **Deny**
fails the build (`Failed to find credentials ... status -128`, then `fatalError`):
SwiftPM does not fall back to an anonymous download. Every dependency is public, so no
credential is needed.

Workaround (no code change): resolve once by hand with the keychain disabled, into the
scratch path the build script uses, then rebuild:

```sh
OUT=$(ls -d apps/desktop/src-tauri/target/debug/build/transcribe-soniqo-*/out)
direnv exec . swift package --disable-keychain \
  --package-path crates/transcribe-soniqo/swift-lib \
  --scratch-path "$OUT/swift-rs/soniqo-swift" resolve
```

This must be repeated if `target/` is cleaned or the crate's build hash changes (e.g.
after an upstream sync touches it). The proper fix is upstream passing
`--disable-keychain` in `build.rs`.

### Node version warning
Upstream's `engines` wants Node `^22.23.4 || ^24.22.1 || >=26.12.1`; this machine has
26.0.0. Warning only so far. If it bites, pin a newer Node for this repo via `fnm` in
`.envrc`.

## Dev-mode code signing and permissions
`apps/desktop/scripts/dev-runner.mjs` ad-hoc signs `target/debug/desktop` on every run
with the fixed identifier `com.hyprnote.dev` and a designated requirement on that
identifier alone, so macOS permission grants can survive rebuilds. Which app macOS
actually attributes a grant to, when the binary is launched from a terminal or editor,
is T-BUILD-03.

## Global agent config: nothing written
The Rust side can install a Claude Code `Stop` hook (and Codex / opencode equivalents)
into the user's global agent config. The hook runs `char claude notify`. History: in
March 2026 the CLI was called `char` and `claude notify` read the hook's JSON from stdin,
with a "TODO: write to app DB" (unfinished agent-activity logging). The subcommand was
removed days later and the CLI was rebuilt as `anarlog` in July, but the installer still
writes the dead command. No desktop UI calls the installer; on startup the app only
refreshes the hook if one is already present, so it's inert unless installed by hand.

Removed: branch `remove-agent-hook-installer` (cut from `main`, offered upstream as
T-PROJ-03) deletes the installer and the startup refresh; it is merged into `macalla`.

Settings → Developers → Skills writes an `anarlog` skill into `~/.claude/skills/` (and
the Codex, Cursor, opencode equivalents). That is a live, user-initiated feature, so it
is disabled only in this fork: `MACALLA_DISABLE_AGENT_SKILLS` in
`apps/desktop/src-tauri/src/commands.rs`, mirroring the App Store build.

## Bundled app (for recording)
Dev mode can't hold macOS audio permissions: the prompt names the launching editor or
terminal, not the app. Recording uses an ad-hoc-signed debug bundle instead:

```sh
direnv exec . cargo xtask prepare-binaries     # CLI + browser helper, release builds
cd apps/desktop && direnv exec . pnpm tauri build --debug --bundles app \
  --features direct-distribution \
  --config '{"bundle":{"createUpdaterArtifacts":false,"externalBin":["binaries/check-permissions","binaries/char-chrome-native-host","resources/cli/anarlog-cli"],"macOS":{"signingIdentity":"-"}}}'
cd ../.. && B="apps/desktop/src-tauri/target/debug/bundle/macos/Anarlog Dev.app"
rm -f "$B/Icon"$'\r'; xattr -cr "$B"            # custom-icon file the app writes at launch
codesign --force --sign - --identifier com.hyprnote.dev \
  --requirements '=designated => identifier "com.hyprnote.dev"' \
  --entitlements apps/desktop/src-tauri/Entitlements.plist \
  "$B"
```

- `createUpdaterArtifacts: false`: upstream signs updates with a private key we don't have.
- The re-sign matters: Tauri's ad-hoc signature pins the exact binary (`cdhash`), so every
  rebuild would look like a new app to macOS and lose its permissions. Pinning the
  requirement to the identifier (as upstream's dev runner does) keeps grants across builds.
- Launch from Finder or `open`, never from a terminal, so macOS treats the app as
  responsible for itself. Output: `apps/desktop/src-tauri/target/debug/bundle/macos/`.
- The app writes a custom Finder icon (`Icon\r` plus a FinderInfo xattr) into its own
  bundle at launch. `codesign` refuses a bundle carrying it, so clear it before re-signing.
- Quit the running app before relaunching a new build. `prepare-binaries` is only needed
  when the CLI changes; frontend or icon changes need just the last two steps.
- After a rebuild, expect keychain prompts: the identifier requirement does **not**
  carry keychain trust across builds (see Keychain below). Click **Allow** or "Always
  Allow", never Deny.
- Debug builds never self-update (`updater2` returns early under `debug_assertions`), so
  the "Automatically install updates" toggle is harmless here.

## Keychain: voiceprints and prompts
- **What's stored:** service `com.anarlog.dev.secure-store` in the login keychain
  (`~/Library/Keychains/login.keychain-db`, local, not iCloud). One item per secret:
  the API key (`v2:ai-provider-api-keys:…`), confirmed voiceprints
  (`v2:voiceprint_exemplars:<uuid>`, kept for good) and voiceprint candidates
  (`v2:voiceprint_candidates:<uuid>`, 10–20 per recording, 45-day expiry). A voiceprint
  is a speaker embedding (numbers, base64), not audio. `app.db` holds only the reference
  (`keyring_scope`, `keyring_key`).
- **Why it prompts (working explanation):** each item trusts only the exact binary that
  created it or was last allowed to read it. The `codesign` identifier requirement keeps
  *privacy* grants (mic, system audio) across rebuilds, but not keychain trust. Items
  from older builds are confirmed to prompt; whether current-build items stay silent is
  T-BUILD-13. "Always Allow" covers one item only.
- **When:** the expiry sweep (`cleanup_expired_voiceprint_candidates`) runs about 2 min
  after launch and then every 6 h. Deleting an item reads it first
  (`plugins/store2/src/chunked.rs`), which prompts for items from an older build. On
  2026-12-21 that was 60+ prompts at one launch.
- **Deny is worse than Allow:** the sweep ignores a failed delete and drops the database
  row, leaving an orphaned item nothing will clean up.
- **Missing items are safe:** every candidate read skips a missing item, and deleting a
  missing item counts as success. So stale candidates can be removed from the keychain
  alone, with the app quit; the database rows then expire quietly.
- **Cleanup recipe** (used 2026-12-21, no prompts): list candidate accounts with their
  creation date from `security dump-keychain ~/Library/Keychains/login.keychain-db`
  (metadata only; `svce`, `acct`, `cdat` fields), keep those created before the current
  binary's build time, and for each run
  `security delete-generic-password -s com.anarlog.dev.secure-store -a "<acct>"`.
  Test one first; it should finish instantly. Leave exemplars and the API key.
- **Don't** run `security dump-keychain -a` (access lists) on this keychain: it hung for
  over 2 minutes, possibly behind a dialog. Never `-d` (decrypts, prompts per item).
- Open question and fix: TODO.md → T-BUILD-13.

## Day-to-day use
- **CLI:** on launch the app symlinks its CLI to `~/.local/bin/anarlog-dev`. The CLI picks
  its database by the name it's invoked as, so `macalla` is a wrapper script in
  `~/.local/bin` that execs `anarlog-dev` (a plain symlink would read the wrong database).
  `meetings list` is newest-first, with UTC dates.
- **Transcript to Claude:** `macalla meetings list`, then
  `macalla meetings export <id> --format markdown -o <file>.md`. `--format json` adds word
  timings. `meetings transcript` pages at most 500 words (`--offset`).
- **Floating bar** (red waveform pill, recordings only): Settings → Meetings → "Show
  floating bar"; reopen it from the note's ⋯ menu → "Open floating panel". Excluded from
  screen capture: verified invisible to call participants and to screenshots.
- **Menu-bar (tray) icon** shows the note title and an animated level meter while
  recording, and *is* visible in a full-screen share (the menu bar appears when the
  pointer reaches the top). Kept off: Settings → General → "Show tray icon".
- **Audio:** with a speaker instead of headphones, the far end leaks into the mic channel
  as garbled extra "Speaker N" lines; the app drops some of it as echo. Untested: a
  speakerphone's own mic, whose hardware echo cancellation should help.
- **Summaries** run on demand (Generate summary, T-BUILD-09) with whichever LLM is
  selected in Settings → AI → LLM.
  - **Apple's on-device model:** context is small (about 4K tokens), so a 48-minute
    meeting fails; short calls work.
  - **oMLX (local server):** provider **Custom**, Base URL `http://127.0.0.1:8000/v1`
    (with `/v1`, no trailing slash), API key = the oMLX key (kept in the app, never in
    the repo), model from the dropdown. No code change needed: the localhost→Deepgram
    rule applies only to transcription. Streams progressively. Restart oMLX first if a
    big model is still loaded, and don't Re-transcribe while it's summarizing.
    **Default summary model: Qwen 3.5** (from 2026-11-07). If oMLX is down, Generate
    summary fails with no fallback; switch to Apple until it's back.
  - **Reasoning effort:** Low/Medium/High do nothing with oMLX (it ignores
    `reasoning_effort`); thinking models think by default. **Off** (Custom provider only,
    T-BUILD-11) sends `chat_template_kwargs.enable_thinking: false`, which oMLX honours.
  - **Format check is shallow:** only the first ~30 characters are validated (a `# `
    heading, matching the template's first section if one is set). Drift later in the
    summary never triggers a retry.
  - The app sends no `max_tokens` except to Anthropic, so a runaway answer stops only at
    the server's limit. An empty response with HTTP 200 (oMLX's memory guard) is untested.
- **App icon:** Macalla ships Blueprint rotated 180° (`icons/dev`, `resources/dev*`, picker
  previews) and unlocks the icon picker (`MACALLA_UNLOCK_APP_ICONS` in
  `settings/appearance/app-icon.tsx`).

## MCP server (Claude Desktop and Cowork)
In use from 2026-12-21: Cowork tasks can call it.
- **Setup:** in `~/Library/Application Support/Claude/claude_desktop_config.json`, under
  `"mcpServers"`: `"macalla": {"command": "/Users/<you>/.local/bin/macalla", "args":
  ["mcp"]}`. Full path (no `~`, no PATH lookup); the `macalla` wrapper, never
  `anarlog-dev`. Quit Claude Desktop with ⌘Q and reopen. Log:
  `~/Library/Logs/Claude/mcp-server-macalla.log`.
- **Tools** (`apps/cli/src/mcp.rs`): read-only `list_meetings`, `get_meeting`,
  `get_meeting_transcript`, `export_meeting`, `list_folders`,
  `get_recurring_meeting_history`, `list_proposals`, `get_proposal`,
  `get_recording_import`. Writing: `propose_summary_edit` and `propose_memo_edit` (held
  until applied in the app), `decline_proposal`, `import_recording` (creates a meeting
  from an audio file; needs the app running). Cowork briefs should name which are allowed.
- **Data:** reads `app.db` directly; the app needn't be running for reads. Times are UTC.
  No meeting has a calendar link (no calendar connected in the app), so match
  appointments by `started_at`/`ended_at`. `list_meetings` is newest first, 200 per page,
  no date filter.
- **Rebuilds:** the app refreshes the `anarlog-dev` symlink at launch and the wrapper
  follows it, so the config survives rebuilds. T-BUILD-12 keeps the `com.hyprnote.dev`
  data folder, so the server keeps reading the same database.

## Blocked: silent cloud fallback for live transcription
With no live-capable model configured (e.g. Soniqo's model still downloading), upstream
starts the session anyway with an empty server URL, which resolves to the Deepgram adapter
and dials Deepgram's cloud (401 without a key). Macalla guards this in `listener-core`: an
empty URL resolves to after-recording mode (`resolve_transcription_mode`), and the live
adapter refuses an empty URL. Batch always names an explicit provider, so it has no
equivalent silent fallback.
