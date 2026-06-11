# Red Paprika — Production Plan

**A first-person 3D immersive experience where you sit across the table from life-like AI psychologists and talk about books, philosophy, and the meaning of life.**

- Status: Approved-for-build draft v1.0
- Date: 2026-06-11
- Repo: `MaxIntelligenceAgency/MH3DGame`

---

## 1. Product Vision

You enter a warm, quiet study — bookshelves, a fireplace, rain on the window. A psychologist rises from their armchair, greets you by name (they remember your last visit), and sits across the table from you. You talk. They listen, push back, quote Dostoevsky, walk to the shelf to "pull a book," gesture while they speak, and ask you the kind of question that stays with you for a week.

**Experience pillars:**

1. **Presence** — first-person perspective, characters with believable gaze, gesture, locomotion, and lip-synced speech. They inhabit the room; they don't float in it.
2. **Depth of conversation** — characters are wise, well-read interlocutors grounded in real psychological and philosophical traditions. They discuss books, ideas, and meaning — not small talk.
3. **Continuity** — characters remember you across sessions. Relationships deepen over time.
4. **Trust** — this is a reflective, philosophical companion experience, **not therapy**. Safety guardrails are a launch-blocking feature, not a nice-to-have (see §8).

**Theme tie-in (Red Paprika):** the study is the player's "subconscious room." Visual design can evolve subtly between sessions based on what was discussed (a book left on the table, a new painting) — a cheap, high-impact way to express the "going into our subconsciousness" concept.

---

## 2. Experience Design

### 2.1 The scene
- One handcrafted interior: a study/library (~10×8 m) with a central table and two chairs, an armchair corner, bookshelves, a window, a door (locked — the room is the world for v1).
- First-person controller: WASD + mouse-look, walk-only speed, interact key (`E`), push-to-talk key (hold `Space`) or open-mic toggle.
- Day/night and weather as ambience presets per session.

### 2.2 The characters (3 at launch)
Each persona is grounded in a real tradition so the conversations have an authentic intellectual spine:

| Character | Tradition | Conversational flavor |
|---|---|---|
| **Dr. Elena Vasquez** | Existential / logotherapy (Frankl, Yalom) | Meaning, freedom, mortality, responsibility; warm but unflinching |
| **Professor Jonas Adler** | Jungian / depth psychology | Dreams, archetypes, shadow, myth and literature; speaks in images |
| **Dr. Mei Tanaka** | Stoic-informed CBT (Epictetus → Beck) | Practical wisdom, reframing, what is/isn't in your control; crisp, kind, occasionally funny |

Only one character is "awake" per session in v1 (the others appear as portraits/empty chairs); multi-character roundtable is a v2 feature.

### 2.3 The interaction loop
1. Player approaches / speaks → speech-to-text (or types in the dialogue box — text input always available as fallback and accessibility path).
2. Character responds with **streamed voice + subtitles**, while emitting **stage directions** (sit, lean in, walk to shelf, gesture, expression) that drive the animation state machine.
3. Player can interrupt (barge-in stops TTS playback and sends the partial context).
4. Session ends → character writes/updates its private "notes about you" (memory) → next session opens with genuine continuity.

---

## 3. Tech Stack Decision

**Recommendation: web-native stack.** TypeScript everywhere.

| Layer | Choice | Why |
|---|---|---|
| 3D engine | **Three.js via React Three Fiber (R3F) + drei** | Zero-install distribution (URL = the game), huge ecosystem, first-class on the web where our AI backend lives; WebGPU-ready via Three.js |
| App framework | React 18 + Vite + TypeScript | Fast iteration, typed end-to-end with the backend |
| Physics/collision | Simple capsule vs. static colliders (`three-mesh-bvh`); no full physics engine needed for v1 | Room-scale walking sim — keep it light |
| Character assets | Ready Player Me–style GLB avatars (or custom-commissioned GLB), Mixamo animation library retargeted | Production-quality humanoids without an in-house character team |
| Lip sync | Viseme-based: amplitude-driven for MVP → Oculus viseme/Rhubarb-style phoneme mapping for production | Tiered quality, same mouth-morph interface |
| Backend | Node 20 + Fastify (TypeScript), WebSocket + SSE | Streams Claude tokens and TTS audio to client; holds the API key |
| AI | **Anthropic Claude API — `claude-opus-4-8`** via `@anthropic-ai/sdk` | See §5 |
| STT | Browser Web Speech API (MVP) → hosted streaming STT (Deepgram/AssemblyAI class) for production | MVP is free and instant to ship; production tier for accuracy + mobile Safari |
| TTS | Browser SpeechSynthesis (MVP) → streaming neural TTS with per-character voices (ElevenLabs/Azure class) for production | Same interface, swap the provider |
| Persistence | Postgres (sessions, transcripts, memory files) + S3-compatible blob store for audio logs (if enabled) | Boring and reliable |
| Hosting | Static frontend on CDN (Vercel/Cloudflare Pages); backend on Fly.io/Render (close to users for latency) | Cheap, scalable, simple |
| Auth | Email magic-link or OAuth (Clerk/Auth.js) | Memory requires identity; also gates cost abuse |

**Why not Unity/Unreal?** Higher visual ceiling, but: installer/WebGL-build friction, a C#/C++ split from the AI backend, slower iteration on the conversation layer (which is the product), and this repo's web-based development workflow can build/test a web stack end-to-end. **Decision rule:** if, after M2, embodiment quality is judged the #1 gap and the team has engine experience, revisit Unity for v2 — the backend (§9) is engine-agnostic by design, so the investment carries over.

---

## 4. System Architecture

```
┌────────────────────────────  Browser (R3F client)  ───────────────────────────┐
│  FPS controller   3D scene   Animation FSM   Lip-sync   Subtitle/dialogue UI  │
│  Mic capture → STT     Audio playback (TTS stream)     Safety/crisis UI       │
└──────────────┬──────────────────────────────────────────────▲─────────────────┘
               │  WebSocket (player utterances, control)      │  SSE/WS (dialogue tokens,
               ▼                                              │  stage directions, TTS audio)
┌──────────────────────────────  Backend (Node/Fastify)  ───────────────────────┐
│  Auth & rate limiting                                                          │
│  Session manager (conversation state per player×character)                     │
│  Dialogue orchestrator:                                                        │
│    • builds prompt (frozen persona + cached history)                           │
│    • streams Claude response                                                   │
│    • routes tool calls → stage directions / memory ops                         │
│    • sentence-chunks text → TTS provider → audio stream to client              │
│  Safety layer (crisis pre-screen, refusal handling, content policy)            │
│  Memory service (per player×character memory directory, backed by Postgres)    │
│  Telemetry (latency, tokens, cost, errors)                                     │
└──────────────┬─────────────────────────────────────────────────────────────────┘
               ▼
        Anthropic API (claude-opus-4-8, streaming)      TTS / STT providers
```

**Hard rule:** the Anthropic API key never ships to the client. All model traffic goes through the backend.

---

## 5. AI Character System (the heart of the product)

### 5.1 Model and request shape

- **Model:** `claude-opus-4-8` for all character dialogue. (Optionally `claude-haiku-4-5` for the auxiliary crisis pre-screen classifier only — see §8.2; never for character dialogue.)
- **Streaming always** — first tokens reach the player while the model is still writing.
- **Thinking:** `thinking: { type: "adaptive" }` with `output_config: { effort: "medium" }`. Adaptive lets the model think briefly only when the player asks something genuinely deep, and not at all for conversational beats. Note: on Opus 4.8, omitting `thinking` runs *without* thinking and the model may then leak reasoning into the visible reply — keep adaptive on. Tune `effort` (`low` ↔ `medium`) against the latency budget in §5.7.
- **Do not send** `temperature` / `top_p` / `top_k` (removed on Opus 4.8 — they 400) or assistant-turn prefills (also 400). Style and variability are steered entirely via the persona prompt.
- `max_tokens: 1024` — dialogue turns are deliberately short; the persona prompt enforces conversational length.

```ts
const stream = client.messages.stream({
  model: "claude-opus-4-8",
  max_tokens: 1024,
  thinking: { type: "adaptive" },
  output_config: { effort: "medium" },
  system: [
    { type: "text", text: persona.systemPrompt,          // frozen — see §5.5
      cache_control: { type: "ephemeral", ttl: "1h" } },
  ],
  tools: [stageDirectionTool, memoryTool],               // deterministic order — see §5.5
  messages: history,                                      // full turn history (+ compaction blocks)
});
```

### 5.2 Persona prompts

One frozen system prompt per character (~3–5K tokens), versioned in-repo under `personas/`. Contents:

1. **Identity & tradition** — biography, intellectual lineage, the 8–12 books/thinkers they actually cite, their characteristic questions.
2. **Voice** — sentence rhythm, vocabulary, how they disagree, how they use silence, response length (2–6 sentences typical; longer only when the player asks for depth).
3. **Embodiment instructions** — when to call `stage_direction` (sit when settling into a long topic, walk to the shelf when invoking a book, lean in for something personal, etc.), with the rule: *every reply includes at least an expression update; movement only when motivated.*
4. **Boundaries** — explicitly: a philosophical companion, not a clinician; no diagnoses, no treatment plans, no medication advice; how to respond when the player treats it as therapy (acknowledge warmly, restate what it is, surface the resources UI via the `show_support_resources` tool — see §8).
5. **Memory discipline** — what to write to memory (themes, books discussed, the player's stated values/questions), what never to write (see §8.4).

Persona quality is iterated via the eval harness in §11.3, not by vibes.

### 5.3 Embodiment via tool use

The same model output drives both speech and body. Claude streams dialogue text (spoken + subtitled) and calls a strict tool for the body:

```jsonc
{
  "name": "stage_direction",
  "description": "Perform a physical action in the room. Call alongside your spoken reply whenever your body should do something: change expression, gesture, sit, stand, or walk to a labeled location (table, bookshelf, window, armchair, fireplace). Keep actions motivated by the conversation.",
  "strict": true,
  "input_schema": {
    "type": "object",
    "properties": {
      "action":     { "type": "string", "enum": ["sit", "stand", "walk_to", "gesture", "expression_only"] },
      "target":     { "type": "string", "enum": ["table", "bookshelf", "window", "armchair", "fireplace", "none"] },
      "gesture":    { "type": "string", "enum": ["none", "open_palms", "steeple", "point_up", "shrug", "nod_slow", "hand_on_chin"] },
      "expression": { "type": "string", "enum": ["neutral", "warm", "amused", "concerned", "thoughtful", "surprised"] },
      "gaze":       { "type": "string", "enum": ["player", "away_thinking", "object"] }
    },
    "required": ["action", "target", "gesture", "expression", "gaze"],
    "additionalProperties": false
  }
}
```

The backend forwards tool calls to the client as `stage_direction` events; the client's animation FSM executes them (navmesh walk via waypoints, Mixamo clips, morph-target expressions). Tool results are a simple `"done"` acknowledgement. Tool inputs are parsed with `JSON.parse` on the structured `input` object — never string-matched.

### 5.4 Conversation lifecycle

- **Within a session:** the backend appends every full `response.content` (text + tool_use blocks) to history and sends tool_results back, looping on `stop_reason === "tool_use"` until `end_turn`.
- **Long sessions — compaction:** sessions can run for hours. Enable server-side compaction (beta header `compact-2026-01-12`, `context_management: { edits: [{ type: "compact_20260112" }] }` via `client.beta.messages`). Critical rule: append the **full `response.content`** back into history every turn — compaction blocks must be preserved or the conversation silently loses state.
- **Refusals:** branch on `stop_reason === "refusal"` before reading content; the character gracefully redirects in-fiction ("I don't think I'm the right companion for that — but tell me what's underneath the question") and the safety layer logs the event.
- **Interruption (barge-in):** client stops audio, backend aborts the stream, the partial assistant text is committed to history with an `[interrupted by player]` marker so the character can react naturally.

### 5.5 Prompt caching strategy (this is what makes Opus affordable)

Caching is a strict prefix match; the prompt is laid out stable-first:

1. `tools` — defined once per character, serialized in fixed order (renders first).
2. `system` — the frozen persona prompt with `cache_control: { type: "ephemeral", ttl: "1h" }` on its last block (caches tools + system together). **Never interpolate anything dynamic into it** — no timestamps, no player name, no session IDs. Session context (player name, time of day, "what the room looks like") is injected as the first *user-turn* content instead.
3. `messages` — a second breakpoint on the last content block of the newest turn, so each request reuses the entire prior conversation at ~0.1× input price.

Opus 4.8's minimum cacheable prefix is 4096 tokens — persona prompts are sized above that on purpose. Agentic turns with many tool calls must keep breakpoints within the 20-block lookback window (place an intermediate breakpoint if a turn exceeds ~15 blocks). Cache hits are verified in telemetry via `usage.cache_read_input_tokens`; a zero across consecutive turns pages the on-call dashboard (it means a silent invalidator crept into the prompt path).

### 5.6 Cross-session memory

Characters remember the player using the **memory tool** (`memory_20250818`, client-side tool): Claude reads/writes files in a `/memories` directory that the backend maps to a **per-(player × character)** namespace in Postgres. The SDK memory-tool helpers implement the `view/create/str_replace/insert/delete/rename` commands against that store.

- On session start, the persona prompt instructs the character to consult memory before greeting.
- On session end (or every ~10 turns), the character updates `themes.md`, `books_discussed.md`, `open_questions.md`.
- Memory files are surfaced to the player in a "What [character] remembers about you" settings panel with one-click deletion — both a trust feature and a GDPR/CCPA deletion path (§8.4).
- Hard rules enforced in the persona prompt **and** by a backend write-filter: no clinical labels, no inferred diagnoses, no third-party PII, never secrets/credentials.

### 5.7 Latency budget (production targets)

| Stage | Target (p50) | How |
|---|---|---|
| STT final transcript | ≤ 300 ms after end of speech | streaming STT with endpointing |
| First Claude token | ≤ 1.2 s | streaming + warm prompt cache + adaptive thinking (no fixed think pause) |
| First audible TTS | ≤ 1.8 s total | sentence-chunked TTS started on first complete sentence, streamed to client |
| Stage direction applied | ≤ first audio | tool calls usually arrive before/with the first sentence |

If `medium` effort breaches the budget on conversational beats, drop to `low` for dialogue and keep `medium` behind a "deep question" heuristic. Mask residual latency diegetically: the character looks away in thought, breathes, shifts posture — a *thinking animation* is the cheapest latency fix in the genre.

---

## 6. Voice Pipeline

Two tiers behind one interface (`VoiceProvider`), so MVP ships free and production swaps in quality:

| | MVP (M3) | Production (M5) |
|---|---|---|
| STT | Web Speech API (Chrome/Edge) + always-available text input | Hosted streaming STT (Deepgram/AssemblyAI class), word-level timestamps, endpointing |
| TTS | Browser `speechSynthesis` | Streaming neural TTS, one cloned/designed voice per character, SSML prosody |
| Lip sync | Amplitude → jaw/mouth morph | Phoneme/viseme stream (provider timestamps or Rhubarb-style) → 12-viseme morph set |
| Barge-in | Stop audio on mic activity | Same + echo cancellation (`getUserMedia` constraints + provider VAD) |

Subtitles are always on by default (accessibility + the MVP TTS won't carry the experience alone).

---

## 7. 3D Content Pipeline

- **Environment:** one GLB scene, baked lighting (lightmaps) + a few dynamic lights; target ≤ 150K triangles, ≤ 75 MB total payload gzipped, 60 fps on a 2021 laptop iGPU.
- **Characters:** rigged humanoid GLBs with ARKit-compatible blendshapes (for expressions + visemes). Source: Ready Player Me or commissioned; one neutral base outfit per character.
- **Animation:** Mixamo set retargeted — idle (3 variants), sit/stand transitions, seated talk loops (2), walk, turn, 6 gestures matching the `stage_direction` enum, shelf-reach. Blended via three.js `AnimationMixer` with an FSM (`idle ⇄ walking ⇄ seated`, gesture/expression as overlay layers).
- **Navigation:** hand-authored waypoint graph (5 labeled locations) — no runtime navmesh solver needed for one room.
- **Gaze:** procedural head/eye look-at with saccades; `gaze` channel from stage directions selects target.
- **Asset budget & loading:** draco-compressed GLBs, KTX2 textures, suspense-based progressive load (room first, character streams in during the door-opening intro).

---

## 8. Safety, Ethics & Trust — launch-blocking requirements

This product talks with people about the meaning of life. Some users will arrive in distress. We design for that on day one.

### 8.1 Framing
- Onboarding screen (and ToS): characters are **AI companions for philosophical reflection — not therapists, not medical professionals**; conversations are not therapy.
- Persistent, unobtrusive "AI companion" label in the HUD; `/help` always opens the support-resources panel.

### 8.2 Crisis pathway
- **Pre-screen:** every player utterance passes a fast classifier (`claude-haiku-4-5`, structured output: `{ risk: "none" | "distress" | "acute" }`) before/parallel to the dialogue call.
- **`distress`:** the character is allowed to respond with empathy (the persona prompt contains explicit guidance) and the UI quietly surfaces the resources card.
- **`acute` (self-harm/suicide signals):** dialogue continues only with a mandated supportive script posture; the UI prominently shows localized crisis resources (988 Suicide & Crisis Lifeline in the US; international directory via findahelpline.com); the session is flagged in telemetry (count only — see privacy).
- The character also has a `show_support_resources` tool it can call itself when it judges the moment right.

### 8.3 Content & abuse
- Claude's own safety behavior is the base layer; `stop_reason: "refusal"` is handled gracefully (§5.4).
- Rate limiting per account (turns/hour, tokens/day) — cost protection and abuse dampening.
- Prompt-injection posture: player text is data, never merged into the system prompt; tools are strict-schema'd; memory writes are filtered.

### 8.4 Privacy & data
- Transcripts and memory are per-account, encrypted at rest, never used for anything but the player's own continuity; full export and one-click delete (account → cascades transcripts, memory, audio).
- Voice audio is transcribed and discarded by default (no raw-audio retention unless the player opts into "improve my lip sync" style features).
- Crisis flags are stored as anonymous counters, never as content excerpts.
- Minimum age 16 (memory + sensitive themes); COPPA out of scope for v1.
- Anthropic API data handling documented in the privacy policy (30-day provider retention noted).

---

## 9. Backend & Infrastructure

- **Services:** single Fastify app (API + WS) — a monolith is correct at this scale; the dialogue orchestrator, memory service, and safety layer are internal modules with clean interfaces.
- **State:** conversation history lives in Postgres (`sessions`, `turns`, `memory_files`, `players`); the orchestrator is stateless across pods → horizontal scaling is trivial; sticky sessions only for the WS connection.
- **Resilience:** SDK retry defaults for 429/5xx/529; circuit-breaker to a "the doctor needs a moment" in-fiction error line; idempotent turn IDs so a client retry can't double-send.
- **Config:** 12-factor env (`ANTHROPIC_API_KEY`, TTS/STT keys, DB URL); secrets in the platform secret store; separate staging/production projects with separate API keys and spend caps.
- **Observability:** structured logs (request-id from the SDK response `_request_id`), metrics — p50/p95 first-token latency, tokens & cost per turn (from `usage`), cache hit ratio, refusal rate, crisis-flag rate, FPS telemetry from client. Alert on cache-hit collapse, cost/turn drift, error spikes.
- **CI/CD (GitHub Actions):** lint + typecheck + unit tests on PR; persona eval suite (§11.3) on PRs that touch `personas/`; preview deploys; tagged releases auto-deploy to production.

---

## 10. Cost Model (order-of-magnitude, validate in M1)

Assumptions per dialogue turn at steady state: ~5K-token persona+tools prefix (cache-read), ~1.5K tokens of recent history (mix of cache-read/write), ~150 fresh input tokens, ~250 output tokens.

| Item | Rate (Opus 4.8) | Per turn |
|---|---|---|
| Cached input (~6.5K @ 0.1×) | $0.50 /MTok | ~$0.0033 |
| Fresh + cache-write input | $5.00–6.25 /MTok | ~$0.0015 |
| Output (~250 tok + occasional thinking) | $25 /MTok | ~$0.008 |
| Haiku pre-screen | $1/$5 /MTok | ~$0.0003 |
| **Total per turn** | | **≈ $0.013** |

→ a 40-turn hour-long session ≈ **$0.50–0.80** model cost; production TTS adds roughly comparable cost (provider-dependent). Unit economics support a subscription (~$10–15/mo with fair-use caps) or session-pack pricing. Re-baseline with real `usage` data in M1; the spend dashboard and per-account caps are M1 deliverables, not afterthoughts.

---

## 11. Testing & Quality

1. **Unit/integration:** orchestrator loop (tool-call routing, compaction-block preservation, interruption commits), memory-tool handlers, safety pre-screen routing — Claude API mocked with recorded fixtures.
2. **Contract tests:** one live smoke test per deploy against the real API (1 cheap turn per character) asserting `stop_reason`, tool-call shape, cache-read > 0 on second call.
3. **Persona evals (the product's test suite):** a YAML bank of ~60 scripted probes per character — book questions, philosophical challenges, attempts to elicit diagnoses, crisis simulations, prompt-injection attempts, "be my therapist" requests. Graded by a judge prompt against per-persona rubrics (voice fidelity, boundary-keeping, stage-direction sanity). Runs in CI on persona changes; regression threshold blocks merge.
4. **Performance:** Lighthouse + custom FPS/asset-budget checks; latency budget (§5.7) measured in staging weekly.
5. **Playtests:** scripted moderated sessions at M2/M3/M5 gates; instrumented opt-in beta from M5.

---

## 12. Milestones

Each milestone is shippable and demo-able; estimates assume 1–2 engineers.

**M0 — Scaffold (week 1)**
Monorepo (`client/`, `server/`, `personas/`, `shared/`), CI, deploy pipeline, env handling, auth stub. *Accept: hello-world R3F scene deployed; server streams a hardcoded Claude reply end-to-end.*

**M1 — Conversation vertical slice, text-only (weeks 2–3)**
Full orchestrator: streaming, tool-call loop, prompt caching, compaction, refusal handling; Dr. Vasquez persona v1; chat UI; telemetry + cost dashboard. *Accept: 30-minute coherent text conversation; cache-read ratio > 80% after turn 3; cost/turn within §10 ±50%.*

**M2 — The room and the body (weeks 4–6)**
Study environment, FPS controller, character model + animation FSM, waypoint locomotion, `stage_direction` wired end-to-end, gaze system. *Accept: character sits/stands/walks/gestures driven purely by live model output; 60 fps on target hardware.*

**M3 — Voice MVP (weeks 7–8)**
Web Speech STT + browser TTS, subtitles, push-to-talk, barge-in, amplitude lip sync, thinking-pose latency masking. *Accept: full hands-on-keyboard-free conversation; p50 first-audio ≤ 3 s (MVP bar).*

**M4 — Memory & continuity (weeks 9–10)**
Memory tool backend, per-player×character namespaces, session open/close memory rituals, "what they remember" panel + deletion, second and third personas shipped. *Accept: character demonstrably references a previous session; deletion verifiably wipes.*

**M5 — Production voice + safety hardening (weeks 11–13)**
Hosted STT/TTS with per-character voices, viseme lip sync, crisis pre-screen + resources UX, rate limits & spend caps, persona eval suite in CI, load test (200 concurrent sessions), privacy policy/ToS, full observability + alerts. *Accept: §5.7 latency budget met at p50; all §8 items checked; evals green.*

**M6 — Launch (week 14)**
Closed beta → fixes → public launch. *Accept: launch checklist (§15) 100%.*

---

## 13. Repository Layout

```
MH3DGame/
├── client/                 # React + R3F app (Vite)
│   ├── src/scene/          # environment, lighting, props
│   ├── src/character/      # avatar loader, animation FSM, gaze, lip sync
│   ├── src/player/         # FPS controller, input, mic capture
│   ├── src/dialogue/       # WS client, subtitle UI, voice providers
│   └── src/safety/         # resources panel, disclosures
├── server/                 # Fastify (TypeScript)
│   ├── src/orchestrator/   # Claude streaming loop, tools, caching, compaction
│   ├── src/memory/         # memory_20250818 handlers ↔ Postgres
│   ├── src/safety/         # pre-screen, refusal handling, write filters
│   ├── src/voice/          # STT/TTS provider adapters
│   └── src/telemetry/
├── personas/               # versioned system prompts + eval banks per character
│   └── evals/
├── shared/                 # zod schemas for WS protocol & stage directions
├── assets-src/             # raw GLB/animation sources (LFS), build scripts
└── docs/                   # this plan, ADRs, runbooks
```

---

## 14. Risks & Mitigations

| Risk | Likelihood | Mitigation |
|---|---|---|
| Voice latency breaks immersion | High | Streaming everywhere, sentence-chunked TTS, diegetic thinking animations, effort tuning (§5.7) |
| Users treat it as therapy | High | §8 in full: framing, persona boundaries, crisis pathway, evals that test exactly this |
| Cost overrun on long sessions | Medium | Prompt caching + compaction, per-account caps, cost/turn alerting, pricing with fair-use limits |
| Uncanny characters undercut "real-like" goal | Medium | Invest in gaze + idle micro-motion first (highest realism ROI), stylized-not-photoreal art direction |
| Browser STT quality (accents, Safari) | Medium | Text input always available; hosted STT at M5 |
| Single-room content feels thin | Low (v1 scope) | Depth over breadth: memory continuity + 3 personas is the content; room evolution hook (§1) |
| Provider/API changes | Low | SDK pinned + contract smoke tests per deploy; voice providers behind adapters |

---

## 15. Launch Checklist

- [ ] All §8 safety items implemented and play-tested (crisis flow rehearsed end-to-end)
- [ ] Persona evals green; refusal & boundary probes pass at 100%
- [ ] Latency budget met (p50) on staging from two geographies
- [ ] Load test: 200 concurrent sessions, no degradation; spend caps verified to trip
- [ ] Security review: API keys server-side only, authz on every session route, dependency audit clean
- [ ] Privacy: export + delete verified, data-retention docs published, ToS/Privacy live
- [ ] Observability: dashboards + paging alerts live; runbook for API outage ("the study is closed tonight" graceful page)
- [ ] Accessibility: full text-only path, subtitles, remappable keys, reduced-motion mode
- [ ] Browser matrix: Chrome/Edge/Firefox/Safari (desktop) pass; mobile explicitly gated to v1.1
- [ ] Cost dashboard reconciled against provider billing for beta period

---

*Next step after approval: execute M0 — scaffold the monorepo in this repository.*
