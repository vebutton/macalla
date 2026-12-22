# Macalla — ToDo

> The single durable task register. Committed to a **public** repo, so every line stays
> generic: no personal details, nothing work-related, no video-conferencing product
> names. Specifics live in `CLAUDE.local.md`. Build and resolution dates are fine.

## Rules
- **ID:** `T-<SLUG>-<nn>`. Permanent, never reused, never renumbered. Numbered per track.
- **Slugs** come from CLAUDE.md → Tracks, plus `PROJ` for project/repo plumbing that
  belongs to no track. A new track is added to CLAUDE.md first, by agreement, never
  invented here.
- **An item is work that finishes.** Anything that recurs, or would never close, is a
  Standing operation (section 4): no ID, no checkbox.
- **Track and deliverable are fixed at creation.** If the deliverable changes, close the
  item with a pointer and open a new one that references the old ID. Don't retitle.
- **New items** append at the end of their track. Propose each one with a proposed ID
  and wait for agreement.
- **Closed items** stay in place, ticked: `(resolved YYYY-MM-DD: outcome)`. Move them to
  Archive only when the resolution no longer informs current work.
- **Item detail is current state only:** what's left, what it waits on, priority,
  dependencies, pointers. What happened and when goes in `macalla/session-state.md`.
- **Open questions live only here** (section 3). Requirements and design docs point to
  this section instead of keeping their own lists.
- **This is the only durable task list.** The in-session todo tool is scratch. At end of
  session, reconcile it into this file, and give every open or next-step line written to
  `macalla/session-state.md` an ID or an Unscheduled line, or drop it deliberately.
- **Refer to items by ID everywhere** (CLAUDE.md, docs, commit messages), never by
  position ("pickup item 3"). A commit that does an item's work names its ID.

## 1. Items

### PROJ — Project and repo plumbing
- [x] T-PROJ-01 Set a repo-local personal commit identity (hard gate before any commit) (resolved 2026-10-31: set in `.git/config`; verify with `git config --show-origin user.email` on any new clone)
- [x] T-PROJ-02 Create the fork, place it at the project path, and add the `macalla` branch with the project files (resolved 2026-10-31: fork public, `macalla` is the default branch, `main` tracks `upstream/main`, local-only files in `.git/info/exclude`)
- [ ] T-PROJ-03 Upstream PR: remove the dead coding-agent hook installer (branch `remove-agent-hook-installer`, cut from `main`)
- [ ] T-PROJ-04 Demo video: screen-record a walkthrough of recording a session with Macalla, then transcribing and summarizing it on demand, for use as project proof

### BUILD — Track 1: Own Build Recording a Webinar
- [x] T-BUILD-01 Install the pinned toolchain: rustup (Rust 1.94.0), pnpm 11.1.1, process-compose, Xcode Metal Toolchain (resolved 2026-10-31: sandboxed to this repo via a local-only direnv `.envrc`: keg-only Homebrew rustup gives 1.94.0 here while Homebrew `rust` stays the default elsewhere; process-compose 1.124.0 release binary in local-only `.tools/bin`; Homebrew pnpm auto-switches to 11.1.1; Metal Toolchain was already present)
- [x] T-BUILD-02 Install workspace dependencies and get `pnpm dev:desktop` to launch the app (resolved 2026-10-31: app launches to onboarding; needed cmake and a keychain-free Swift resolve, see `macalla/build-notes.md`)
- [x] T-BUILD-03 Grant macOS microphone and system-audio permissions and confirm both are captured (resolved 2026-11-01: granted to the bundled app; mic and system audio both transcribed in a test recording)
- [x] T-BUILD-04 Set up GPU on-device transcription (Soniqo or whisper.cpp) and confirm it transcribes (resolved 2026-11-01: Soniqo Parakeet Batch, after recording; 52 s test transcribed locally in ~3 s with no network transcription attempt)
- [x] T-BUILD-05 Test: record and transcribe a recorded webinar played from YouTube (resolved 2026-11-01: a 48-minute recorded video transcribed completely on-device, 6,940 words with no missing blocks, about 4 minutes after stop including speaker labels; headset, mixed and speaker audio also tried in a two-way video call)
- [x] T-BUILD-06 Final check: record and transcribe a live webinar (resolved 2026-11-13: many live webinars recorded across several video-call platforms and audio devices, including back-to-back sessions; on-demand transcription and summaries suit that well)
- [ ] T-BUILD-07 Configure a third-party transcription API as the fallback and confirm it transcribes
- [x] T-BUILD-08 Build an ad-hoc-signed `.app` bundle with the embedded `anarlog` CLI, and confirm the CLI lists and reads recent meetings (resolved 2026-11-01: bundle in daily use; `macalla` wrapper in `~/.local/bin` lists, reads and exports meetings to Markdown; rebuild steps in `macalla/build-notes.md`)
- [x] T-BUILD-09 On-demand transcription and summaries (fork change): nothing runs automatically after a recording, upload or relaunch (resolved 2026-11-07: switch in `apps/desktop/src/macalla.ts`; Re-transcribe and Generate summary on demand; post-stop view fix `8576136607` built and confirmed. Doesn't apply with audio retention "none")
- [x] T-BUILD-11 Thinking "Off" option (fork change): Reasoning effort → Off on the Custom provider sends `chat_template_kwargs.enable_thinking: false`, so thinking models on oMLX summarize without thinking (resolved 2026-11-13: built, re-signed and confirmed in the app; summaries with Off return quickly)
- [ ] T-BUILD-12 Optimized bundle: build the recording app in release mode with debug assertions kept on, time on-device transcription and speaker labelling before and after, and keep whichever build wins
- [ ] T-BUILD-13 Keychain prompts on voiceprint expiry: confirm that candidates made by the current build expire without prompting, and if they don't, sign with a stable identity so rebuilds stop multiplying prompts
- [ ] T-BUILD-14 Export asks where to save (fork change): note export opens a macOS save dialog instead of writing straight to the Export location or Downloads
- [ ] T-BUILD-15 Assign the whole mic channel at once (fork change): naming a speaker on a mic-channel line can apply to every mic line, as it already does for remote speakers

## 2. Item detail

### PROJ
- **T-PROJ-04** — Source session: a staged personal video call with several
  participants planning the Christmas holidays. Scripted so it carries no work content
  and is safe to show publicly. It needs several speakers (to show speaker labels),
  stated goals, decisions, to-dos with owners, and dates, so the summary has real action
  items to pick up. Record the call with Macalla, then screen-record transcribing and
  summarizing it on demand with the default template.

### BUILD
- **T-BUILD-07** — Upstream supports bring-your-own-key transcription providers (Settings
  → Transcription). The key stays in the app's local settings, never in the repo. A
  hosted provider receives the meeting audio. Provider choice and the meaning of
  "fallback" are open questions (section 3).
- **T-BUILD-12** — Not started; not urgent. Why: the bundle is a debug build, so the
  Soniqo Swift/MLX library (its `build.rs` follows Cargo's profile) and the workspace
  crates (`opt-level 0`) run unoptimized, and `src-tauri/target` holds 34 GB (32 GB of
  it `debug/`). A plain release build is ruled out: without `cfg(debug_assertions)` upstream
  switches the data folder from `com.hyprnote.dev` to `anarlog` (`crates/storage/src/global.rs`;
  `app.db` has a fallback, audio and `store.json` don't) and enables the self-updater.
  So build with `CARGO_PROFILE_RELEASE_DEBUG_ASSERTIONS=true` on the `tauri build`
  command only (not the CLI build, not `.envrc`). Steps:
  1. Baseline in the current build: import a copy of one 30–60 min recording as a new
     note (don't re-transcribe a real note), fresh launch, oMLX stopped, on power. Read
     `soniqo_batch_completed` and `local_diarization_completed` `elapsed_ms` from
     `app.log`. Rough reference from the log: ~36 min of audio took 3.5 min to
     transcribe plus 6.1 min of speaker labelling.
  2. Back up `~/Library/Application Support/com.hyprnote.dev/` (~1.1 GB) and copy the
     current `Anarlog Dev.app` out of `target/` as the rollback.
  3. Release build (drop `--debug`, add the env var), redo the Soniqo keychain-free
     resolve under `target/release/build/`, re-sign. Bundle moves to
     `target/release/bundle/macos/`.
  4. Verify: old notes, audio playback, settings, templates and the oMLX key all present;
     no `Application Support/anarlog/` created; the `macalla` CLI still lists meetings.
  5. Re-run the same import and compare both timings.
  6. If it wins: delete `target/debug` and the root `target/`, update `macalla/build-notes.md`.
     If not: restore the copied app, delete `target/release`, and instead shrink the
     debug cache (`CARGO_PROFILE_DEV_DEBUG=line-tables-only`, optionally
     `CARGO_INCREMENTAL=0`, in `.envrc`; about 20 GB estimated). Delete the test notes.
  **Keychain cost (found 2026-12-21, see T-BUILD-13):** a new binary isn't trusted by
  any existing keychain item, so after the switch every voiceprint and the API key
  prompt once, and candidates prompt again as they expire. Settle T-BUILD-13 first.
- **T-BUILD-13** — Check on or after 2026-12-28. The first candidates made by the
  current build (Nov 12) expire 2026-12-27/28. No prompts: close it, cause confirmed as
  "items trust only the exact binary that made them". Prompts: click **Allow**, never
  Deny (Deny orphans the item), and plan a stable signing identity (a free Apple
  Development certificate gives a `teamid:` partition that survives rebuilds) before
  T-BUILD-12. Existing items would still need one more round of approvals or a
  cleanup. Background and the cleanup recipe: `macalla/build-notes.md` → Keychain.
- **T-BUILD-14** — After T-BUILD-13 (its rebuild brings back keychain prompts). Upstream
  already has the save dialog, gated to the App Store build: `export-modal.tsx`
  (`isAppStoreBuild() ? save(...) : defaultPath`). Change: add a switch to
  `apps/desktop/src/macalla.ts` and use it in that condition; `dialog:default` already
  allows `save`. The dialog opens on the Export location setting (or Downloads), so that
  setting still picks the starting folder. Cancel returns `null`, which upstream already
  handles. No-code alternative in the meantime: Settings → General → Storage → Export
  location.
- **T-BUILD-15** — Why: mic-channel words carry no `speaker_index` (the mic is assumed to
  be one person), so the assign picker hides "Apply to all" (`speaker-assign.tsx`,
  `showAssignmentScope`) and `upsertSpeakerAssignment` (`stt/utils.ts`) forces segment
  scope. Naming yourself in an older recording meant one paragraph per click. Remote
  speakers with an index already apply to all (confirmed 2026-12-22). Change: for a
  `DirectMic` segment with no index, allow scope "all" for channel 0 with
  `speaker_index: null`; check that the TS scope resolver and the renderer accept a
  null index for a channel-wide assignment. No voiceprint gain: the operator's voiceprint
  already exists from the isolated mic. Check first (no code): the operator's own person
  record has an empty name; set it in the profile and see whether mic lines then show
  the name. Rides on the same rebuild as T-BUILD-12/14.

## 3. Open questions
- Which third-party transcription API is the fallback? Resolves at T-BUILD-07.
- Does "fallback" mean switching provider by hand when the GPU path fails (which
  upstream appears to support), or automatic failover (which would be a code change,
  beyond Track 1)? Resolves at T-BUILD-07.

## 4. Standing operations
Recurring work: no IDs, no checkboxes, tracked by last-run date.

| Operation | Cadence / trigger | Last run | Notes |
|---|---|---|---|
| Sync upstream | Before a build session, or when upstream fixes are wanted | 2026-11-13 (fast-forward, web docs and CI only) | Fast-forward `main` to `upstream/main`, then merge `main` into `macalla`. Re-check pinned toolchain versions after syncing. Check whether `apps/cli/src/mcp.rs` changed: the MCP server is relied on from Cowork. **Watch:** unmerged upstream branch `devin/…-advanced-pro-gates` (2026-11-10) puts custom template authoring, scheduled recording and advanced Chat helpers behind Pro. If it lands, the next sync would lock editing the default summary template; unlock it in the fork like the app-icon picker. Reviewed 2026-11-13: `upstream/main` 5 commits ahead (web docs, CI action pinning), no app code. |

## 5. Unscheduled
Ideas that came up but aren't committed work. No ID until promoted into a track.
- Make one small change of our own to learn how the Rust backend, Tauri bridge and React
  frontend connect. Compare Claude Code's built-in subagents with the operator's own
  coding-subagent framework on the same change.
- Bring in a repo-scanning/query tool before touching the Rust audio or transcription
  internals, if the work gets that deep.
- Better local summary models. Connected: oMLX through the built-in **Custom** LLM
  provider (settings only, see `macalla/build-notes.md`). Default model: Qwen 3.5 (best
  so far, about 7.5/10; LFM2-2.6B about 5/10). Default summary format (2026-11-13): the
  operator's own simplified user template, set as default in the app; good enough and
  fast. Auto stays unchanged. Revisit prompts and Auto when the bigger local models
  on the Mac Studio are in place; the harness in `lab/summary-test/` stays for that. Accurate
  summaries of long meetings go to an off-machine model, chosen per meeting; no chunking.
  Possible small fork changes if wanted: a `max_tokens` cap for non-Anthropic providers;
  letting a template skip the default format rules, or a real length cap
  (today it equals the transcript length). Never run alongside Ollama.
- Remember the last note view (Summary, Memos or Transcript) when switching notes; today
  every note opens on the summary. Opened notes start with `view: null`
  (`store/zustand/tabs/schema.ts`), and `useCurrentNoteTab` (`session/components/shared.tsx`)
  then falls back to the first summary. Small fork change; next up (T-BUILD-10 to be agreed).
- Let the note title be edited while recording too (header input is still hidden while
  live; one-line change in `outer-header/index.tsx`). Renaming after recording is done.
- Contribute a fix upstream (branch from `main`, never `macalla`).
- Build on the MCP server now in use from Cowork (set up 2026-12-21, see
  `macalla/build-notes.md` → MCP server): e.g. meeting-prep or follow-up workflows.
  Recordings carry no calendar link, so calendar matching is by time; connecting the
  calendar in the app would link future recordings to events.
- Voiceprint storage: upstream keeps every voiceprint as its own keychain item (about
  1,200 here), so any trust change prompts once per item. Better: one keychain item
  holding a key, voiceprints encrypted in `app.db`. Also, the expiry sweep ignores a
  failed keychain delete and then drops the database row, which orphans the item.
  Upstream-worthy; also a possible fork change.
- Name recurring speakers from voiceprints. Today (2026-12-22) only the operator's own
  voice is confirmed (66 exemplars from the headphone mic channel); ~1,150 candidates are
  unnamed, there is one person record and no note lists participants, so automatic
  speaker naming never runs. How it works: naming a speaker in a transcript with "all"
  scope promotes that meeting's candidates to a voiceprint (`stt/queries.ts` →
  `promote_voiceprint_candidates`). Later meetings are matched only against people listed
  as participants on the note, and only with 2+ remote participants (1:1s are named from
  the participant list); match floor 0.62, margin 0.08 (`crates/voiceprint/src/matching.rs`).
  Steps: 1. Check whether summaries use assigned speaker names or "Speaker N"; if not,
  this does little for summaries. 2. Get participants onto notes: connect the calendar
  (see the direct-calendar line below) or add them by hand. 3. Name speakers in a few
  recent multi-person meetings (candidates expire after 45 days). Possible fork change:
  when a note has no participants, match against all known voiceprints. Each named
  voiceprint is another keychain item, so settle T-BUILD-13 first. Confirmed
  2026-12-22: adding attendees and re-transcribing names no one new (log
  `known_speakers_loaded humans=6`, `diarization.identified=0`), so the first meeting
  with new people always needs manual naming; "Apply to all" on a remote speaker labels
  every line. Mic-channel lines can't be assigned in bulk (T-BUILD-15).
- Remove the upsell UI (e.g. "Get Pro" on the Summary tab) from the Macalla build. Done
  so far: the app-icon picker is unlocked.
- Real word timestamps for Soniqo Parakeet batch transcripts: keep the model's own
  timings instead of synthesizing them (`listener2-core` batch/simple/local.rs keeps only
  text; `transcribe-soniqo` responses.rs estimates timing). Upstream-worthy.
- Connect to a local OpenAI-compatible speech server (e.g. oMLX, on this Mac or another
  machine on the home network; both count as local) so one model serves every tool. Needs
  an adapter change: today any localhost URL is treated as Deepgram-compatible. Live
  transcription would come from another project once proven on the target hardware.
  Consolidation only, not accuracy: Soniqo Parakeet stays, and oMLX's endpoint would
  drop speaker labels.
- Start/stop recording from a script (e.g. an `anarlog://` deep link callable with `open`),
  a candidate for the small-change learning item above. First check whether calendar-based
  "Start when meeting begins" / "Stop when meeting ends" already covers webinars (auto-stop
  may rely on the mic, which a listen-only webinar doesn't use).
- Direct calendar connection that bypasses the vendor's cloud (ICS feed or the app's own
  OAuth). Try first: add the calendar account to macOS Internet Accounts and use the
  app's local Apple Calendar provider, which never touches the vendor's servers.

## 6. Archive
Closed items whose resolution no longer informs current work.
