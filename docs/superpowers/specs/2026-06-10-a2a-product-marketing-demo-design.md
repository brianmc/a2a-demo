# A2A Product-Marketing Demo — Design

**Date:** 2026-06-10
**Author:** Brian McManus
**Status:** Approved (brainstorming complete)

## Summary

A demo application showing two Claude Code agent teams collaborating over the
Google Agent-to-Agent (A2A) v1.0 protocol. **AI-Product-Team** (an existing
Claude Code extension that runs the Working Backwards methodology) is modified
so that, between Stage 1 (Press Release) and Stage 2 (FAQs), it automatically
dispatches an A2A task to a **Marketing-Team** — a new Claude Code-backed
service with a coordinator agent that fans out to three parallel specialists
(market researcher, competitive analyst, positioning strategist) and curates
their outputs into a Positioning Package. The package is folded into Stage 2's
context, materially improving the FAQ stage's grounding.

A single-page dashboard observes the run via an inline A2A proxy and presents
the same event stream in two modes: a **PM mode** showing the workflow and
the rendered positioning artifact, and a **Dev mode** showing live A2A
envelopes, SSE events, and parallel specialist tracks.

## Goals

1. **Demonstrate genuine inter-agent collaboration between two Claude Code
   systems** — not a parent/subagent relationship, but two peer systems
   discovering each other and exchanging tasks over a wire protocol.
2. **Be authentically A2A on the wire** — Agent Card discovery, JSON-RPC,
   SSE-streamed task lifecycle, Artifact delivery — recognizable to anyone
   familiar with the Google A2A v1.0 spec.
3. **Tell a real product story** — the positioning artifact is meaningful and
   measurably improves the next stage of Working Backwards, not theatre.
4. **Serve two audiences from one run** — PM/business mode and developer mode
   from the same event stream, toggle in the dashboard.
5. **Run on one laptop with one launcher** — `./scripts/demo-up` plus an
   interactive `claude` session brings up the whole demo.

## Non-goals

- Full A2A spec coverage (no push notifications, no OAuth, no multi-modal
  artifacts, no signed Agent Cards).
- Distributed deployment (single host only).
- Multi-tenancy / multiple concurrent Working Backwards sessions sharing one
  Marketing-Team.
- Long-running server stability or production hardening.
- TypeScript implementation parity (Python only).
- Persistent task storage across server restarts.

## Industry context (why this shape)

As of mid-2026, the agreed stack for production multi-agent systems is **MCP
for tool/data access** (vertical) and **A2A for inter-agent coordination**
(horizontal). MCP crossed 97M downloads; A2A v1.0 (April 2025 → v1.0 early
2026) is now backed by 150+ orgs including Microsoft, AWS, Salesforce,
ServiceNow, IBM, with ACP folded into it under the Linux Foundation.

Sources: Google A2A v1.0 spec; Anthropic Claude Agent SDK (Python) headless
mode; the open-source `ericabouaf/claude-a2a` reference wrapper.

When both peers happen to be Claude Code, four implementation options are
viable. We chose the option that is most authentically A2A on the wire while
fitting a single laptop:

| Option | Description | Used? |
|---|---|---|
| Subagent / Task tool | In-process delegation, not actually two systems | No |
| MCP server fronting Team B | Team B as a tool of Team A (vertical, not peer) | No |
| **A2A wrapper around each team** | True peer protocol on the wire | **Yes** |
| Hybrid (A2A on wire, MCP inside) | Production-shaped; defer the MCP layer for a v2 | Future |

## Audience and demo modes

| Mode | Audience | Shows |
|---|---|---|
| PM | Product managers, business leaders | Timeline of stages, positioning artifact rendered, before/after FAQs |
| Dev | Engineers, AI builders | Agent Card pretty-printed, JSON-RPC envelopes, SSE event log, parallel specialist tracks, raw Artifact |

Both modes are rendered from the same underlying event stream — the toggle is
a presentation switch, not a different backend.

## Architecture

### Repos involved

```
a2a-demo/                          ← NEW: this repo
  apps/
    proxy/                         inline A2A proxy + dashboard websocket fanout
    dashboard/                     single-page React app (PM + Dev modes)
    marketing-team/                Team B server (A2A wrapper + coordinator + specialists)
  scripts/
    demo-up
    demo-down
    demo-rehearse                  recorded fixture replay for stage demos
    demo-record                    capture fresh golden run
  tests/
    fixtures/golden-runs/          replay fixtures (committed)
  docs/
    a2a-cheatsheet.md              reference for dev-view audience
    superpowers/specs/             design + plan docs
  README.md

AI-Product-Team/                   ← MODIFIED
  .claude/agents/
    a2a-marketing-client.md        NEW agent: speaks A2A to the proxy
  .claude/skills/working-backwards/
    SKILL.md                       MODIFIED: between Stage 1 PASS and Stage 2,
                                   invoke a2a-marketing-client
  templates/
    positioning-page.tsx           NEW: site/ Positioning page when artifact lands
```

### Process topology (one laptop)

```
┌─────────────────────────────────┐     ┌─────────────────────────────────┐
│ Terminal 1: AI-Product-Team     │     │ Browser: localhost:5173         │
│   `claude`                      │     │   Dashboard (PM / Dev toggle)   │
│   /working-backwards <idea>     │     └───────────▲─────────────────────┘
│                                 │                 │ WS: dashboard events
│   stage 1 PASS triggers         │                 │
│   a2a-marketing-client agent ───┼──┐              │
└─────────────────────────────────┘  │  HTTP+SSE    │
                                     │  A2A         │
                                     ▼              │
                         ┌───────────────────────┐  │
                         │ Proxy   :9000         │──┘ mirrors envelopes
                         │  (FastAPI)            │
                         │  fwd→ :9100           │
                         └───────────┬───────────┘
                                     │  HTTP+SSE A2A
                                     ▼
                         ┌───────────────────────────────────┐
                         │ Marketing-Team A2A server :9100   │
                         │   /.well-known/agent.json         │
                         │   POST  /rpc       (JSON-RPC)     │
                         │   GET   /tasks/{id}/events (SSE)  │
                         │                                   │
                         │   Coordinator (Claude Agent SDK)  │
                         │     ↳ Market Researcher  (parallel)
                         │     ↳ Competitive Analyst (parallel)
                         │     ↳ Positioning Strategist (parallel)
                         │     ↳ Curation pass               │
                         └───────────────────────────────────┘
```

### Ports

| Service | Port | Notes |
|---|---|---|
| Dashboard | 5173 | Vite dev server, static SPA |
| A2A Proxy | 9000 | Inline forwarder, dashboard WS fanout |
| Marketing-Team server | 9100 | Real A2A endpoint per Agent Card |

## Components

### C1. Marketing-Team A2A server (`apps/marketing-team/`)

**Purpose:** expose Team B over A2A. Receive a positioning task, run the
coordinator, stream progress, return a Positioning Package Artifact.

**Endpoints:**

```
GET  /.well-known/agent.json     Agent Card (static JSON)
POST /rpc                        JSON-RPC 2.0: tasks.send, tasks.get, tasks.cancel
GET  /tasks/{id}/events          SSE stream (tasks.sendSubscribe semantics)
```

**Agent Card (abridged):**

```json
{
  "name": "Marketing-Team",
  "description": "Product marketing research, competitive analysis, and positioning.",
  "url": "http://localhost:9100",
  "version": "0.1.0",
  "capabilities": { "streaming": true, "pushNotifications": false },
  "skills": [{
    "id": "positioning-package",
    "name": "Produce a Positioning Package",
    "description": "Given a Press Release and target customer, return market context, competitive landscape, and positioning recommendations.",
    "inputModes": ["text/markdown", "application/json"],
    "outputModes": ["text/markdown"]
  }]
}
```

**Internal shape:** one FastAPI app, in-memory task store (`task_id` → state),
one Coordinator instance per active task.

**Dependencies:** Claude Agent SDK (Python), FastAPI, uvicorn, sse-starlette,
httpx, pydantic.

### C2. Coordinator agent

**Purpose:** decide which specialists to fan out to, run them in parallel,
curate their outputs into the Positioning Package.

**Interface:** called by the A2A server with `(task_id, brief:
PositioningBrief)`. Emits `ProgressEvent`s. Returns final `PositioningPackage`.

**Logic:**

1. Read the brief (press release + feature idea + optional context).
2. Select specialists from the roster (default for the demo: all three; the
   selection prompt lives in `coordinator.md` for transparency).
3. Spawn parallel `asyncio.gather` over selected specialists. Each is a fresh
   `ClaudeSDKClient.query()`.
4. As each completes, emit `specialist.completed` with the draft section.
5. Run a curation pass: one more SDK call combining the drafts into the final
   Positioning Package markdown (exec summary + three sections + FAQ
   recommendations).
6. Hand the Artifact back to the A2A server.

**Dependencies:** the three specialist prompts, Claude Agent SDK,
`seed-knowledge/`.

### C3. Specialists (×3)

Each specialist is a single Claude Agent SDK call with its own system prompt.
Tool access limited to `Read` so they can ground in
`apps/marketing-team/seed-knowledge/` — a curated set of public-domain
extracts the demo seeds for determinism and offline-friendliness.

| Specialist | Input | Output (markdown section) |
|---|---|---|
| Market Researcher | brief + seed-knowledge | TAM signals, trends, adjacent markets |
| Competitive Analyst | brief + seed-knowledge | Competitor matrix, positioning gaps |
| Positioning Strategist | brief + seed-knowledge | Positioning statement, 3 messaging pillars, taglines |

### C4. A2A Proxy (`apps/proxy/`)

**Purpose:** be a faithful, transparent A2A proxy between Team A and Team B
and mirror every envelope to the dashboard.

**Endpoints:**

```
GET  /.well-known/agent.json     forwards
POST /rpc                        forwards JSON-RPC, mirrors request+response
GET  /tasks/{id}/events          forwards SSE, mirrors each event
GET  /_dashboard/events          SSE stream to dashboard (envelopes + meta)
```

**Key behavior:** does **not** modify A2A traffic. Adds two HTTP headers
(`X-A2A-Demo-Trace-Id`, `X-A2A-Demo-Hop`) for dashboard correlation. Writes
`runs/{trace_id}.jsonl` for replay. Total ~150 lines of FastAPI.

**Dependencies:** httpx, sse-starlette, FastAPI.

### C5. Dashboard (`apps/dashboard/`)

**Purpose:** render the run for two audiences from a single event stream.

**Interface:** static SPA on `:5173`. Subscribes to `GET
/_dashboard/events`. Mode toggle in the header. Buffers last 500 envelopes per
task on the proxy side so dashboard reconnects don't lose state.

**PM mode renders:**

- Timeline: `Press Release ✓ → Consulting Marketing-Team… → Stage 2 unlocked`
- Positioning Package preview (rendered markdown)
- Before/After FAQ comparison (pre-recorded reference run for the "before" side)

**Dev mode renders:**

- Agent Card pretty-printed (top pane)
- JSON-RPC envelopes (request + response), collapsible
- SSE event log with timestamps
- Three parallel specialist lanes with `working → completed` states
- A live "what just happened on the wire" caption above each event

**Dependencies:** Vite + React + TypeScript, no backend.

### C6. AI-Product-Team additions

**C6a. `a2a-marketing-client` agent**
(`.claude/agents/a2a-marketing-client.md`)

- **Purpose:** speak A2A on behalf of Team A. Discover Team B via Agent Card,
  submit a `positioning-package` task, stream progress, write the returned
  Artifact into the session directory.
- **Interface:** called with the path to the validated `press-release.md`.
  Side-effect: writes `working-backwards/{session-id}/positioning.md` and
  returns `{status, artifact_path, reason?}`.
- **Tools allowed:** Bash, Read, Write. No other MCP servers.

**C6b. Working Backwards skill modification**
(`.claude/skills/working-backwards/SKILL.md`)

- Add a small **Stage 1.5 — Consult Marketing-Team** branch between Stage 1
  Critic PASS and Stage 2 kickoff. Dispatches the `a2a-marketing-client`
  agent, waits for `positioning.md`, then folds positioning context into the
  External and Internal FAQ writer prompts.
- Stage 1.5 is **additive, not gating**: a degraded result still lets Stage 2
  proceed without positioning context.

**C6c. `positioning-page.tsx` template**

- When `positioning.md` exists, `site-builder` generates a Positioning page on
  the marketing-ready site alongside Press Release / FAQ / Demo pages.

## Data shapes (cross-boundary)

```python
# Sent: Team A → proxy → Marketing-Team (as A2A Task input)
class PositioningBrief(BaseModel):
    press_release_markdown: str
    feature_idea: str
    session_id: str
    target_audience_hint: str | None = None

# Returned: Marketing-Team → proxy → Team A (as A2A Artifact)
class PositioningPackage(BaseModel):
    executive_summary: str               # ~150 words
    market_section: str                  # markdown
    competitive_section: str             # markdown
    positioning_section: str             # markdown, statement + pillars + taglines
    recommendations_for_faqs: list[str]  # 3–7 bullets feeding Stage 2

# Streamed: progress events on the SSE channel.
# These piggyback on A2A's task lifecycle status updates: `stage` values
# `received`/`selected`/`curation.started`/`completed`/`failed` map onto
# A2A's official task states (submitted, working, completed, failed). The
# `specialist.*` events are A2A custom progress events (implementation-defined
# under the spec) carrying richer per-specialist progress.
class ProgressEvent(BaseModel):
    task_id: str
    stage: Literal[
        "received", "selected",
        "specialist.started", "specialist.completed",
        "curation.started", "completed", "failed"
    ]
    specialist: Literal["market", "competitive", "positioning"] | None
    payload: dict
    ts: str
```

## Data flow (happy path)

1. **Setup.** `./scripts/demo-up` brings up proxy (`:9000`), Marketing-Team
   (`:9100`), dashboard (`:5173`). User opens dashboard, then in a separate
   terminal runs `claude` in `AI-Product-Team/` and starts
   `/working-backwards "<idea>"`.

2. **Stage 1.** `press-release-writer` drafts, `critic` reviews,
   `press-release.md` lands. Stage 1 PASS.

3. **Stage 1.5 begins.** Modified Working Backwards skill invokes
   `a2a-marketing-client`. Agent fetches Agent Card via `GET
   http://localhost:9000/.well-known/agent.json`. Dashboard (Dev mode) shows
   `agent.card.fetched` event.

4. **Task dispatch.** Agent submits `tasks.send` with the
   `PositioningBrief`. Dashboard shows the JSON-RPC envelope and the
   `submitted` response. PM mode shows `Consulting Marketing-Team…`.

5. **SSE subscription.** Agent opens SSE at `/tasks/{id}/events`.

6. **Coordinator selection.** Marketing-Team coordinator selects three
   specialists. SSE emits `selected`.

7. **Parallel specialist fan-out.** `asyncio.gather` over three specialist
   `ClaudeSDKClient.query()` calls. Each emits `specialist.started` then
   `specialist.completed` as it finishes. Dashboard shows three parallel
   lanes filling in.

8. **Curation.** Coordinator runs one curation call combining the three
   drafts. SSE emits `curation.started` then `completed` with the Artifact
   attached.

9. **Artifact delivery.** Agent extracts the `PositioningPackage` from the
   `completed` SSE event, writes `positioning.md` to the session directory,
   returns `{status: "ok"}` to the skill.

10. **Stage 2.** FAQ writers receive `positioning.md` in context.
    `site-builder` runs the new `positioning-page` template. PM-mode
    dashboard shows the rendered Positioning Package.

## Error handling

**Guiding principle:** Stage 1.5 is **additive, not gating**. A
Marketing-Team failure produces a degraded run, never a blocked one.

| # | Failure | Detection | Behavior | Pipeline impact |
|---|---|---|---|---|
| A | Team B unreachable | Connection refused on Agent Card fetch | 3 retries (exp backoff, cap 4s), then write `positioning.md` stub, return `degraded` | Stage 2 runs without positioning context |
| B | Agent Card invalid JSON / wrong schema | Schema validation against Agent Card model | Same as A; error message surfaces which field failed | Same as A |
| C | `tasks.send` rejected (4xx) | JSON-RPC `error` member | Same as A; JSON-RPC error code surfaced in dev-view | Same as A |
| D | SSE stream drops mid-task | 30s without heartbeat (server sends `ping` every 15s) | Fall back to `tasks.get` polling every 5s for up to 5 min | Success if poll completes; else falls into A |
| E | One specialist fails | `asyncio.gather(..., return_exceptions=True)` | Failed section replaced with "unavailable" note; other two sections curated normally | Stage 2 proceeds with partial positioning |
| F | Curation step fails | Exception in curation SDK call | Fallback Artifact = three drafts concatenated, no exec summary | Stage 2 gets drafts but no FAQ recommendations |
| G | Whole task times out (>5 min) | Client-side overall budget; coordinator has 4-min internal budget so it can return partial | Client cancels with `tasks.cancel`, writes stub, returns `degraded` | Same as A |
| H | Proxy failure | 502/504 from `:9000` | Retry once; else case A | Same as A |
| I | Dashboard WS drops | Client-side | Auto-reconnect; proxy buffers last 500 envelopes per task | None — observability only |
| J | User cancels Team A mid-flight | Marketing-Team coordinator notices SSE close | Coordinator keeps running (task is durable server-side); next run could `tasks.get` it | Orphaned task, logged in dev-view |

### Logging & artifacts for postmortem

- `apps/proxy/runs/{trace_id}.jsonl` — every envelope in order with timestamps.
  Canonical record. Replay-able by the dashboard.
- `apps/marketing-team/runs/{task_id}/` — brief, raw specialist outputs,
  final Artifact.
- AI-Product-Team session directory gets one new file (`positioning.md`)
  and one new generated page under `site/` (the Positioning page). No other
  changes to existing session files.

## Testing

Five layers, with replay fixtures used as deterministic regression input.

### Layer 1 — Protocol primitives (pure unit, no LLM, every CI run)

- Agent Card schema validation
- JSON-RPC envelope round-trips (positive + negative tests for error codes
  `-32600`, `-32601`, `-32602`, `-32603`)
- SSE event framing round-trips
- `PositioningBrief` / `PositioningPackage` / `ProgressEvent` schema tests

Target: ~50 sub-second tests.

### Layer 2 — Component tests (mocked LLM, every CI run)

- Proxy forwarding fidelity, header injection, SSE order preservation, slow
  upstream / streaming
- Coordinator selection logic and event sequence (with mocked SDK)
- Partial-failure property tests (any subset of specialist failures → correct
  Artifact)
- `a2a-marketing-client` retry / fallback decisions
- Working Backwards skill: `degraded` vs `ok` branch behavior

### Layer 3 — Real-LLM smoke (on demand, gated by `ANTHROPIC_API_KEY`)

- `make smoke-team-b` (~$0.50, ~2 min) — one full Marketing-Team run against a
  fixed brief; asserts the Artifact shape and non-empty executive summary.
- `make smoke-e2e` (~$3, ~5 min) — full chain through Stage 1 → 1.5 → start of
  Stage 2; asserts `positioning.md` written and folded into FAQ context.

### Layer 4 — Replay-based regression (committed fixtures, every CI run)

- Coordinator replay harness — re-runs the curation step against recorded
  specialist outputs.
- Proxy replay test — replays a recorded envelope log and asserts identical
  dashboard event stream.
- Three pinned golden runs under `tests/fixtures/golden-runs/`:
  1. clean happy path
  2. one specialist failure (case E)
  3. SSE drop + recovery (case D)

### Layer 5 — Demo rehearsal

- `./scripts/demo-rehearse` — fully recorded fake-mode run (both teams'
  LLM calls stubbed with golden-run outputs, real protocol traffic). For
  rehearsing the talk and as a stage fallback.
- `./scripts/demo-record` — capture a fresh golden run from a live execution.
  Recommended morning-of any demo to pick up the latest model behavior.

### Coverage targets

| Layer | Target | When |
|---|---|---|
| Protocol primitives | 100% of envelope/event code | Every commit |
| Component | 90% of `proxy/`, `coordinator.py`, `a2a-marketing-client` | Every commit |
| Replay regression | Dashboard render, curation, proxy forwarding | Every commit |
| Real-LLM smoke | Sanity, demo readiness | Before releases / demos |
| Rehearsal | Stage confidence | Before each live demo |

## YAGNI (explicitly not built)

- A2A push notifications, OAuth, multi-modal artifacts, signed Agent Cards
- Distributed Team B (single coordinator process is fine)
- Persistent task storage across server restarts (in-memory map sufficient)
- Coordinator → specialist retry-with-backoff (case E handles the failure)
- Concurrent multi-session support on Marketing-Team server (works by `task_id`,
  not tested as a goal)
- Authentication on A2A endpoints (localhost only)
- TypeScript SDK parity
- Cross-browser dashboard testing (Chrome current only)

## Open assumptions to lock in during planning

- **Model:** specialists and coordinator use the current default Claude model
  available through the Claude Agent SDK at the time of build. Pin in the plan.
- **API key:** Marketing-Team server reads `ANTHROPIC_API_KEY` from
  environment. AI-Product-Team session already has it. Same key, both sides.
- **Seed knowledge:** the `seed-knowledge/` directory ships with public-domain
  reference material for one or two example product spaces (e.g.,
  "meeting transcript summarizer" used in the data-flow walkthrough).
  Concrete file list lives in the plan.

## References

- Google A2A protocol (v1.0): https://github.com/google/A2A
- Claude Agent SDK (Python): https://github.com/anthropics/claude-agent-sdk-python
- Claude Code headless mode: https://code.claude.com/docs/en/headless
- A2A wrapper reference: https://github.com/ericabouaf/claude-a2a
- AI-Product-Team: https://github.com/brianmc/AI-Product-Team
