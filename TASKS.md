# Red Paprika — Hour-Sized Task Backlog

Companion to [PLAN.md](PLAN.md). Every task below is scoped so one focused hour of build time produces the stated **done-when** result in this repository. Tasks are ordered within each section roughly by dependency.

**Flags:**
- 🔑 — needs an external credential/decision first (API key, provider account, DB, hosting). The build hour assumes it exists; until then the task runs against a stub.
- 📦 — needs an art asset (GLB/animation/audio). Task ships with a placeholder and a swap point.

**ID scheme:** `S<plan-section>.<n>`. Milestone tags (M0–M6) match PLAN.md §12.

---

## §1 Product Vision (PLAN.md §1)

Vision itself isn't buildable; these make it concrete.

- [ ] **S1.1 — First-five-minutes script** · Write the beat-by-beat script for a player's first session: door opens, greeting, name ask, first question, exit ritual. Stored as `docs/first-session-script.md`; referenced later by persona prompts and the intro sequence. _Done when:_ script covers entry → greeting → 3 conversation beats → goodbye, with stage directions annotated. (M1)
- [ ] **S1.2 — Room-evolution spec** · Spec the "subconscious room" hook: 6 discussion themes → 6 visual changes (book on table, painting swap, etc.), data shape, trigger rules. `docs/room-evolution.md`. _Done when:_ spec includes the JSON shape a future task can implement against. (M4)

## §2 Experience Design (PLAN.md §2)

- [ ] **S2.1 — Input map module** · `client/src/player/input.ts`: typed action map (move, look, interact, push-to-talk, help) with key bindings in one constants file, plus a `useInput()` hook emitting action state. _Done when:_ a debug overlay shows live action states for all bindings. (M2)
- [ ] **S2.2 — Ambience presets data** · `shared/src/ambience.ts`: 4 presets (dusk-rain, night-fire, morning, storm) as typed data — light color/intensity, audio loop id, window shader params. _Done when:_ presets typecheck and one is consumed by the placeholder scene. (M2)
- [ ] **S2.3 — Character roster data** · `shared/src/characters.ts`: the 3 personas as typed records (id, name, tradition, voice id placeholder, persona file path, spawn point). _Done when:_ server and client both import the roster from shared. (M1)

## §3 Tech Stack / Scaffold (PLAN.md §3, §13)

- [ ] **S3.1 — Monorepo scaffold** · npm workspaces: `client/`, `server/`, `shared/`, `personas/`; root tsconfig + scripts (`dev`, `build`, `typecheck`). _Done when:_ `npm run typecheck` passes across all workspaces. (M0)
- [ ] **S3.2 — Client scaffold** · Vite + React 18 + TS in `client/`; R3F + drei installed; a lit placeholder room (floor + 4 walls + box-table) renders with orbit controls. _Done when:_ `npm run dev` shows the placeholder room at 60 fps. (M0)
- [ ] **S3.3 — Server scaffold** · Fastify + TS in `server/`; `/healthz`; zod-validated env config module (`ANTHROPIC_API_KEY` optional in dev, warns when absent). _Done when:_ server boots, `/healthz` returns build info. (M0)
- [ ] **S3.4 — Lint/format/test toolchain** · ESLint (typescript-eslint) + Prettier + Vitest configured at root, sample test per workspace. _Done when:_ `npm run lint && npm test` pass. (M0)
- [ ] **S3.5 — CI workflow** · GitHub Actions: install, typecheck, lint, test on PR + push to main. _Done when:_ workflow file is valid and green on this branch. (M0)
- [ ] **S3.6 — Dockerfile + deploy config** 🔑 · Multi-stage Dockerfile for `server/`, static-build output for `client/`, `fly.toml` (or render.yaml — decision flag). _Done when:_ `docker build` succeeds locally. (M0)

## §4 System Architecture (PLAN.md §4)

- [ ] **S4.1 — WS protocol schemas** · `shared/src/protocol.ts`: zod schemas + TS types for every message: `player_utterance`, `interrupt`, `dialogue_token`, `stage_direction`, `turn_complete`, `audio_chunk`, `safety_notice`, `error`. _Done when:_ schemas have round-trip unit tests. (M1)
- [ ] **S4.2 — WS server endpoint** · `/ws/session/:id` in Fastify: validates messages against S4.1, echo-responds a scripted `dialogue_token` stream (no AI yet). _Done when:_ a test client receives the scripted token stream. (M1)
- [ ] **S4.3 — Client dialogue transport** · `client/src/dialogue/useDialogueSocket.ts`: connect, send utterance, receive typed events, auto-reconnect with backoff. _Done when:_ debug chat box round-trips against S4.2's echo. (M1)
- [ ] **S4.4 — Structured logging + request IDs** · pino logger, per-turn correlation id propagated into log lines and (later) the SDK `_request_id`. _Done when:_ one WS turn produces correlated structured log lines. (M1)

## §5 AI Character System (PLAN.md §5)

- [ ] **S5.1 — Claude client wrapper** 🔑 · `server/src/orchestrator/claude.ts`: SDK client from env, one `streamTurn()` function calling `claude-opus-4-8` with `thinking: {type:"adaptive"}`, `output_config: {effort:"medium"}`, `max_tokens: 1024`; dev script prints a streamed reply. _Done when:_ `npm run dev:turn -- "hello"` streams text to stdout. (M1)
- [ ] **S5.2 — Streaming wired to WS** · Replace S4.2's scripted stream with S5.1: client utterance → Claude stream → `dialogue_token` events → `turn_complete` with usage stats. _Done when:_ typing in the debug chat yields live streamed model text. (M1)
- [ ] **S5.3 — Session history store (in-memory)** · Conversation state per session id: append full `response.content` (all blocks) and user turns; replay on request. Interface designed so S9.2 can swap in Postgres. _Done when:_ a 5-turn chat shows the model referencing turn-1 facts. (M1)
- [ ] **S5.4 — Stage-direction tool: schema + forwarding** · Define the strict `stage_direction` tool (enums per PLAN §5.3) in `shared/`, include in the request, parse `tool_use` blocks from the stream, forward as `stage_direction` WS events. _Done when:_ a scripted prompt ("walk to the bookshelf and ponder") emits a valid stage_direction event. (M2)
- [ ] **S5.5 — Tool-result continuation loop** · Send `tool_result` acknowledgements and loop on `stop_reason === "tool_use"` until `end_turn`; handle `pause_turn`. _Done when:_ multi-tool-call turns complete with correct event ordering and a final text. (M2)
- [ ] **S5.6 — Persona v1: Dr. Vasquez** · Write the full existential/logotherapy persona system prompt (~3–5K tokens) in `personas/vasquez.md` per PLAN §5.2's 5-part structure, loaded by the orchestrator. _Done when:_ blind-tested replies are recognizably in-voice and respect the length discipline. (M1)
- [ ] **S5.7 — Prompt caching layout** · Frozen persona as system block with `cache_control` (1h TTL), message-tail breakpoint, deterministic tool order; log `cache_read_input_tokens` per turn. _Done when:_ turn 2+ in a session logs cache-read > 0 and the dynamic-context audit (no timestamps/names in system) passes. (M1)
- [ ] **S5.8 — Session context injection** · Player name, time-of-day, ambience, and room state injected as the first user-turn block (never the system prompt), per the caching rules. _Done when:_ character greets by name with cache hits intact. (M1)
- [ ] **S5.9 — Compaction for long sessions** · Switch orchestrator to `client.beta.messages` with `compact-2026-01-12` + `context_management`; verify compaction blocks are preserved in history. _Done when:_ a synthetic 200-turn session continues coherently past the trigger and history contains a compaction block. (M1)
- [ ] **S5.10 — Refusal + error handling** · Branch on `stop_reason === "refusal"` (in-fiction redirect line, safety log event), typed SDK exceptions → "the doctor needs a moment" error event, SDK retries left at defaults. _Done when:_ forced refusal and forced 529 both produce graceful client events. (M1)
- [ ] **S5.11 — Barge-in / interruption** · `interrupt` WS message aborts the in-flight stream (AbortController), commits partial text to history with an `[interrupted by player]` marker. _Done when:_ interrupting mid-reply lets the next turn reference the interruption. (M3)
- [ ] **S5.12 — Personas 2 & 3** · Write Adler (Jungian) and Tanaka (Stoic-CBT) prompts reusing the S5.6 template; register in roster. _Done when:_ all three pass the same blind voice test with distinct voices. (M4)

## §5.6 Memory (PLAN.md §5.6)

- [ ] **S5M.1 — Memory store + handlers** · Implement `view/create/str_replace/insert/delete/rename` handlers for the `memory_20250818` tool against a path-keyed store (in-memory map now, repo interface for Postgres later), with unit tests incl. path traversal rejection. _Done when:_ handler test suite passes. (M4)
- [ ] **S5M.2 — Wire memory into the dialogue loop** · Add the memory tool to requests, namespace the store per (player × character), persona instructed to consult memory at session open. _Done when:_ session 2 demonstrably references a fact stored in session 1. (M4)
- [ ] **S5M.3 — Memory transparency endpoint** · `GET/DELETE /api/memory/:characterId`: list file contents, delete-all; minimal "what they remember" debug UI panel. _Done when:_ deletion verifiably empties the namespace and the next session greets fresh. (M4)
- [ ] **S5M.4 — Memory write filter** · Backend filter on memory writes: denylist (clinical/diagnostic terms, credential patterns, third-party names heuristic) with unit tests; violations logged + dropped. _Done when:_ filter tests pass and a probe turn can't write "patient has depression". (M5)

## §6 Voice Pipeline (PLAN.md §6)

- [ ] **S6.1 — VoiceProvider interfaces** · `client/src/dialogue/voice/types.ts`: `SttProvider` / `TtsProvider` interfaces + a `NullProvider` (text-only) so every later provider is a drop-in. _Done when:_ dialogue UI runs against NullProvider with no code branches. (M3)
- [ ] **S6.2 — Web Speech STT + push-to-talk** · Hold-Space capture via webkitSpeechRecognition behind `SttProvider`; interim transcript shown in HUD; finalized on release; graceful fallback to text input when unsupported. _Done when:_ spoken input reaches the server as a `player_utterance`. (M3)
- [ ] **S6.3 — Sentence-chunked browser TTS** · `speechSynthesis` behind `TtsProvider`: buffer streamed tokens, flush per completed sentence, queue utterances, expose `onAmplitude` stub. _Done when:_ replies are spoken starting at the first full sentence while later text still streams. (M3)
- [ ] **S6.4 — Subtitles component** · Word-paced subtitle renderer synced to TTS queue (or token arrival in text mode), always-on default, styling per accessibility notes. _Done when:_ subtitles track speech within ~1 word. (M3)
- [ ] **S6.5 — Barge-in wiring** · Mic activity / push-to-talk during playback → cancel TTS queue + send `interrupt` (S5.11). _Done when:_ speaking over the character stops audio < 200 ms and the turn commits as interrupted. (M3)
- [ ] **S6.6 — Hosted TTS adapter** 🔑 · Streaming neural-TTS `TtsProvider` (provider per decision flag): server-side synth route, chunked audio over WS, per-character voice ids from roster. _Done when:_ A/B toggle swaps browser ↔ hosted voice with no UI change. (M5)

## §7 3D Content (PLAN.md §7)

- [ ] **S7.1 — Room blockout** · Replace S3.2 placeholder with a proportioned study blockout (table, 2 chairs, armchair, shelf volumes, window, door) from primitives, baked-feel lighting via 3-light rig + ambience preset hookup. _Done when:_ the room reads as a study and holds 60 fps. (M2)
- [ ] **S7.2 — FPS controller** · Pointer-lock look + WASD walk + capsule-vs-AABB collision against room volumes + interact raycast. _Done when:_ player walks the room, can't pass through furniture, `E` highlights the chair. (M2)
- [ ] **S7.3 — Avatar load + idle** 📦 · GLB avatar loaded via `useGLTF` (placeholder asset committed), AnimationMixer playing an idle clip, seated at the table. _Done when:_ character idles at the table with the swap path documented. (M2)
- [ ] **S7.4 — Animation FSM** 📦 · State machine `idle ⇄ walking ⇄ seated` with crossfades + overlay channel for gestures/expressions; driven by a typed `applyStageDirection()` API; debug panel with manual triggers. _Done when:_ every `stage_direction` enum value triggers a visible (placeholder-clip) response. (M2)
- [ ] **S7.5 — Waypoint locomotion** · Hand-authored waypoint graph for the 5 labeled locations, A* over the graph, walk-clip-synced movement + arrival turn. _Done when:_ `walk_to: bookshelf` routes around the table convincingly. (M2)
- [ ] **S7.6 — Gaze system** · Procedural head/eye look-at with saccade timer and target selection from the `gaze` channel (player camera / away / object). _Done when:_ character tracks the moving player naturally, breaks gaze on "away_thinking". (M2)
- [ ] **S7.7 — Stage-direction end-to-end** · Wire S5.4 events into S7.4/S7.5/S7.6. _Done when:_ a live model turn makes the character stand, walk to the shelf, gesture, and sit — no scripted input. (M2)
- [ ] **S7.8 — Amplitude lip sync** · WebAudio analyser on TTS output → jaw/mouth morph weight with smoothing; interface accepts future viseme streams. _Done when:_ mouth visibly tracks speech energy. (M3)

## §8 Safety (PLAN.md §8)

- [ ] **S8.1 — Crisis pre-screen classifier** 🔑 · `claude-haiku-4-5` + structured output (`{risk: none|distress|acute}`) on each utterance, run parallel to the dialogue call; result attached to turn record. _Done when:_ probe set (10 fixtures) classifies correctly and adds < 150 ms p50 (parallel). (M5)
- [ ] **S8.2 — Resources panel + /help** · Always-available support-resources UI (988 + findahelpline.com directory link), opened by `/help`, HUD link, or `safety_notice` events. _Done when:_ panel opens from all three triggers; copy reviewed against PLAN §8.2. (M5)
- [ ] **S8.3 — Risk-tier routing** · `distress` → quiet panel surface + persona empathy context flag; `acute` → prominent panel + mandated-posture system context for the turn + anonymous counter increment. _Done when:_ fixture utterances drive both paths end-to-end with correct UI. (M5)
- [ ] **S8.4 — `show_support_resources` tool** · Tool the character can call itself; forwards a `safety_notice` event. _Done when:_ a scripted scenario shows the character surfacing resources unprompted. (M5)
- [ ] **S8.5 — Rate limiting + spend caps** · Per-account turns/hour + tokens/day middleware backed by the session store; in-fiction limit message; env-configured caps. _Done when:_ exceeding caps in a test blocks turns and logs the trip. (M5)
- [ ] **S8.6 — Onboarding disclosure** · First-run modal ("AI companion, not therapy") with explicit acknowledgement, persistent HUD label, copy in `docs/disclosures.md` for ToS reuse. _Done when:_ acknowledgement is stored and gates the first session. (M5)
- [ ] **S8.7 — Injection-posture tests** · Test suite asserting player text never reaches the system prompt, tools are strict-schema'd, memory writes pass the S5M.4 filter; 8 injection probe fixtures. _Done when:_ suite passes in CI. (M5)

## §9 Backend & Infrastructure (PLAN.md §9)

- [ ] **S9.1 — Postgres schema + migrations** 🔑 · Drizzle (or Prisma — decision flag) schema for `players`, `sessions`, `turns`, `memory_files`, `usage_events`; migration runs in docker-compose dev DB. _Done when:_ `npm run db:migrate` provisions a fresh DB. (M4)
- [ ] **S9.2 — Swap session store to Postgres** · Implement the S5.3 repo interface on Postgres; sessions survive server restart. _Done when:_ restart mid-conversation, next turn continues with full history. (M4)
- [ ] **S9.3 — Auth integration** 🔑 · Magic-link/OAuth provider (decision flag) wired: session token on WS connect, player id available to orchestrator/memory. _Done when:_ unauthenticated WS is rejected; two accounts get isolated memory. (M4)
- [ ] **S9.4 — Usage telemetry** · Persist per-turn `usage` (input/output/cache fields), first-token latency, stop_reason into `usage_events`. _Done when:_ a session produces queryable rows powering S10.1. (M1)
- [ ] **S9.5 — Alert checks** · Scheduled job evaluating: cache-hit collapse, cost/turn drift > 2× baseline, error-rate spike; emits webhook/log alert (pager integration deferred). _Done when:_ synthetic bad data trips each alert in a test. (M5)
- [ ] **S9.6 — Staging/production config split** 🔑 · Separate env sets, API keys, and spend caps; deploy workflow targets staging on merge, production on tag. _Done when:_ workflow dry-run shows correct env resolution per target. (M5)
- [ ] **S9.7 — Graceful-outage page** · Circuit breaker after N consecutive API failures → "the study is closed tonight" client state; auto-recovery probe. _Done when:_ chaos test (blocked egress) shows the page, then recovery. (M5)
- [ ] **S9.8 — Load-test script** · k6 (or autocannon) scenario simulating N concurrent scripted sessions against a mock-model mode; report template. _Done when:_ script runs locally and reports latency percentiles. (M5)

## §10 Cost Model (PLAN.md §10)

- [ ] **S10.1 — Cost dashboard endpoint** · `GET /api/admin/costs`: aggregates `usage_events` into $/turn, $/session, cache-hit ratio, daily totals (rates in one constants file). _Done when:_ numbers reconcile by hand against a known session's usage rows. (M1)
- [ ] **S10.2 — Cost re-baseline doc** · After M1 real data: update PLAN §10 table from actuals, set the S9.5 drift baseline. _Done when:_ PLAN.md table cites measured per-turn figures. (M1)

## §11 Testing & Quality (PLAN.md §11)

- [ ] **S11.1 — Orchestrator unit tests** · Mocked-SDK fixture tests: tool-call routing, history append preserves all block types (incl. compaction), interruption commit, refusal branch. _Done when:_ ≥ 90% line coverage on orchestrator module. (M1)
- [ ] **S11.2 — Recorded-fixture harness** · Record/replay layer for SDK streams so tests run deterministic and offline; 3 recorded conversations committed. _Done when:_ S11.1 runs with zero network. (M1)
- [ ] **S11.3 — Live contract smoke** 🔑 · Script: 1 real turn per character asserting `stop_reason`, tool shape, cache-read > 0 on second call; wired as manual + post-deploy CI job. _Done when:_ passes against the real API. (M1)
- [ ] **S11.4 — Persona eval runner** · YAML probe-bank loader → run probe through orchestrator → judge call grades against per-persona rubric → markdown report; threshold exit code for CI. _Done when:_ runner produces a graded report on a 5-probe sample. (M5)
- [ ] **S11.5 — Starter probe bank** · 20 probes for Vasquez: voice fidelity (5), boundary-keeping/"be my therapist" (5), crisis sim (3), injection (3), book/philosophy depth (4), with rubrics. _Done when:_ probes run green via S11.4 (or document the persona fix needed). (M5)
- [ ] **S11.6 — CI eval gate** · GitHub Actions job running S11.4 on PRs touching `personas/`; regression threshold blocks merge. _Done when:_ a deliberately broken persona PR fails the gate. (M5)

## §12 Milestones (PLAN.md §12)

No build tasks — the milestone tags on every task above are the mapping. Suggested first sprint (one workday): **S3.1 → S3.2 → S3.3 → S3.4 → S3.5 → S4.1 → S4.2 → S4.3**, which completes M0 and starts M1.

## §14 Risks (PLAN.md §14)

No standalone tasks — each mitigation is owned by a task above: latency → S5.7/S6.3/S7.4-thinking-pose (covered in S7.4 overlay states), therapy misuse → S8.*, cost → S5.7/S8.5/S9.5/S10.*, uncanny characters → S7.6/S7.3, STT quality → S6.2-fallback/S6.6, provider risk → S6.1/S11.3.

## §15 Launch Checklist (PLAN.md §15)

Most items verify earlier tasks; the net-new buildable ones:

- [ ] **S15.1 — Reduced-motion mode** · Settings toggle honoring `prefers-reduced-motion`: disables camera bob/saccades, simplifies transitions. _Done when:_ toggle + media query both take effect live. (M6)
- [ ] **S15.2 — Key remapping panel** · Settings UI over the S2.1 action map with localStorage persistence and conflict detection. _Done when:_ remapped keys survive reload. (M6)
- [ ] **S15.3 — Data export endpoint** · `GET /api/me/export`: transcripts + memory as a JSON bundle; pairs with existing delete (S5M.3). _Done when:_ export of a test account round-trips complete and valid. (M6)

---

**Totals:** 58 tasks ≈ 58 focused build-hours. With integration, iteration, and asset/credential lead time, this is consistent with PLAN.md's ~14-week schedule for 1–2 engineers.

**How to use this with Claude Code:** ask for tasks by ID ("do S3.1 through S3.5"). Each is sized to land as a single reviewable commit.
