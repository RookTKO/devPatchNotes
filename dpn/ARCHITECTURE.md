# QuizBox (DevPatchNotes) — Architecture & Implementation Plan

> Status: **Approved to build Phase 0.5 → Phase 1.** This is the final, reconciled plan. It folds in the three adversarial reviews (distributed-systems, delivery/MVP, and extensibility-seam). Decisions that overrule a reviewer or pick between reviewers are marked **Decision:**. Items that genuinely need a human call are collected in the final section.

---

## 1. Executive Summary

QuizBox is a real-time, host-and-phones multiplayer engine for a family of room-based group games. Two product pillars:

- **Primary pillar — tech quiz:** a competitive, server-scored trivia game (the product wedge; this is what we validate first).
- **Secondary pillar — retro / AAR / social:** non-competitive, host-driven and host-curated formats (retrospectives, after-action reviews, social "superlative" games) that prove the engine is a *platform*, not a quiz app.

**The single acceptance test for the whole design:** *adding a new game is one new module file plus one `register()` call — zero edits to core transport, core state, or core persistence.* Sections 3, 4, 5, and 7 are written so this test holds for **host-driven, non-competitive games** (retro), not just for the favorable player-only competitive case (quiz). Reviewer 3 correctly showed the draft's seam leaked in three places; those leaks are closed below and the Phase-2 acceptance test is **re-pointed at Retro** (the adversarial case), not Social.

**What we are NOT doing in the first playable build:** event sourcing, durable event logs, the full retro/AAR schema, the REST guest-token hop, multi-projection ceremony beyond hiding the answer key, reconnection grace timers, Redis, or the monorepo migration. Those are real, but they are *platform* work and they come *after* a quiz is playable. See Phase 0.5.

---

## 2. Target Architecture

### 2.1 Services (end state)

| Service | Responsibility | Imports |
|---|---|---|
| `apps/web` (Next.js, App Router) | Host + player UI, NextAuth, content-admin REST, static serving | `@dpn/protocol`, `@dpn/game-engine` (types only on the client) |
| `apps/realtime` (standalone Node) | Socket.IO server, authoritative room state, FSM, timers, persistence | `@dpn/protocol`, `@dpn/game-engine` |
| `@dpn/protocol` (package) | Wire types: client↔server events, snapshots, ack contracts, zod edge schemas | — |
| `@dpn/game-engine` (package) | `GameModule` contract, registry, reducer, room state types, per-game modules | `@dpn/protocol` |
| Postgres (Prisma) | Durable: identity, content bank, sessions, results, (later) event log + retro/AAR artifacts | — |
| Redis (Phase 3+) | Socket.IO broadcast adapter; live-room cache; reschedulable timer deadlines | — |

**Decision (topology):** `apps/realtime` is a **standalone Node process** (`http.createServer()` + `new Server(httpServer)`), **not** a Next.js custom server and **not** an App Router route handler. This overrules the "custom-server MVP shortcut" reviewer.

Rationale, and the **Socket.IO/App-Router resolution** in full:

- The existing `src/app/api/socket/route.ts` is **dead code**. It is a Pages-API-style `export default function handler(req, res)` placed under the **App Router** (`src/app/...`). App Router route files are matched only by named method exports (`GET`, `POST`, …); a default export is never invoked. There is no `pages/` directory, so it is never reached as a Pages API route either. It also reaches for `res.socket.server` — a Node `http.Server` handle that **does not exist** in the App Router serverless/edge request model. It cannot host a long-lived Socket.IO server under any configuration. **It is deleted in the first PR**, along with `src/types/next.ts` (the `NextApiResponseServerIO` type that only that file used). All three reviewers independently confirmed this; it is non-controversial.
- Socket.IO needs a persistent `http.Server` it owns and a stable event loop — incompatible with App Router's per-request handler lifecycle and with serverless cold-start/scale-to-zero. Therefore realtime is its own always-on process.
- Because the wire contract lives in `@dpn/protocol` (shared by both `apps/web` and `apps/realtime`), the standalone shape costs nothing extra over a custom server: the same typed events compile on both sides. The standalone shape additionally gives independent scaling, deploy, and restart of the realtime tier.

### 2.2 Component / data-flow diagram

```
            HTTP (NextAuth, content admin REST)
  Browser ───────────────────────────────────────►  apps/web (Next.js)
  (host TV /                                              │ Prisma
   player phone)                                          ▼
        │   WebSocket (Socket.IO, typed @dpn/protocol)  Postgres ◄─┐
        └───────────────────────────────────────►  apps/realtime   │
                                                        │           │
                       intents (commands)               ▼           │
                  ┌──────────────────────────────────────────────┐  │
                  │ per-room serialized command queue (§3.5)      │  │
                  │   dequeue → canAccept → onApply (pure, sync)  │  │
                  │   → commit (version++) → persist (outbox)─────┼──┘
                  │   → project views → broadcast snapshot        │
                  └──────────────────────────────────────────────┘
                                    │ broadcast (Phase 3: via Redis adapter)
                                    ▼
                       host snapshot + per-player redacted snapshots
```

**Intent → snapshot flow:** clients send *intents* (e.g. `player:submitAction`, `host:advance`). They never mutate state. The realtime process serializes intents per room (§3.5), validates, folds them into authoritative `RoomState`, bumps `version`, persists at phase boundaries, projects role-scoped views, and broadcasts. Clients are pure projections of the last snapshot they received.

---

## 3. Game Engine

### 3.1 The single `GameModule` contract

This is the one seam. It is written to be game-agnostic across **all four** game shapes, including host-driven and non-competitive. Reviewer 3's leaks (host actions, quiz-shaped outcomes, host-excluded roster, score in core state, secret config) are all closed here.

```ts
// @dpn/game-engine/contract.ts

// Core state owned by the engine. NOTHING quiz-specific lives here.
export interface ParticipantState {
  id: string;                 // participantId (host or player — unified roster)
  name: string;
  role: 'host' | 'player';
  connected: boolean;
  // NOTE: no `score` here. Score is a quiz concept and lives in module `game` state.
}

export interface RoomState<G = unknown> {
  code: string;
  version: number;            // monotonic; also the phase-epoch source (§3.3)
  phase: string;              // OPAQUE module-defined phase token (not a fixed enum)
  phaseEnteredAtVersion: number; // captured when the current phase was entered (§3.3)
  participants: Record<string, ParticipantState>;  // host + players in ONE roster
  deadlineAt: number | null;  // server epoch ms for the current timed phase, if any
  game: G;                    // module-owned opaque state (quiz puts scores/answers here)
}

// One command algebra. Player AND host gameplay actions are both first-class.
export type Command =
  | { t: 'Join';         participantId: string; name: string; role: 'host' | 'player' }
  | { t: 'Leave';        participantId: string }
  | { t: 'SubmitAction'; participantId: string; payload: unknown } // player gameplay
  | { t: 'HostAction';   participantId: string; payload: unknown } // host gameplay (retro grouping, AAR curation)
  | { t: 'AdvancePhase'; phaseEpoch: number };                     // §3.3 idempotency guard

export interface ActionCtx {
  isHost: boolean;
  serverReceivedAt: number;   // stamped at DEQUEUE; authoritative for windowing (§7.1)
  now: number;
}

export interface GameModule<Cfg = unknown, G = unknown, View = unknown> {
  id: string;                       // e.g. "quiz" — the only place the game is named
  version: number;                  // module schema version, stamped into snapshots

  // PUBLIC config (host-visible settings). Validated at the edge.
  configSchema: ZodSchema<Cfg>;
  // SEALED config: secrets the host/author supplies that MUST NOT reach players
  // (quiz answer keys, social "guess" targets). Structurally separate from `game`/views.
  secretSchema?: ZodSchema<unknown>;

  // Gameplay action payload schema (covers BOTH SubmitAction and HostAction payloads).
  actionSchema: ZodSchema<unknown>;

  // Phase graph (a graph, not a list): id + permitted next phases + WHO may advance.
  phases(): Array<{ id: string; next: string[]; advance: 'host' | 'timer' | 'either' | 'auto' }>;

  init(cfg: Cfg, participants: ParticipantState[]): { state: G; phase: string; deadlineAt: number | null };

  // FSM guard + SINGLE authorization point. May read sealed config.
  // Cross-entity existence/ownership checks (a vote references a cardId / participantId that
  // must exist) live HERE, not in onApply. onApply assumes a valid command.
  canAccept(s: RoomState<G>, c: Command, ctx: ActionCtx, secret: unknown): { ok: true } | { ok: false; reason: string };

  // Pure, SYNCHRONOUS transition. NO I/O. Returns next game state + optional phase move.
  onApply(s: RoomState<G>, c: Command, ctx: ActionCtx, secret: unknown):
    { game: G; phase?: string; deadlineAt?: number | null };

  // Role-scoped projection. Takes participantId (host or player). NEVER receives sealed config.
  viewForParticipant(s: RoomState<G>, participantId: string): View;

  // Terminal outcome: OPAQUE, module-shaped. Quiz → standings; retro → ranked themes + action
  // items; AAR → structured record. Core never sees `Standing[]`.
  outcome(s: RoomState<G>): unknown;

  // OPTIONAL. Competitive games implement it; retro/AAR omit it entirely.
  scorer?: (s: RoomState<G>) => Record<string /*participantId*/, number>;

  // OPTIONAL durable artifacts. Returns rows the module owns; engine writes them generically
  // via the GameArtifact table (§5). Modules with no durable artifacts return [].
  artifacts?(s: RoomState<G>, roundCtx: { sessionId: string; roundId: string }): GameArtifact[];
}
```

**Decisions baked into the contract (reconciling all three reviews):**

- **Opaque phase token**, not a fixed `lobby|game|finished` enum. Overrules reviewers who hardcoded a global enum. Every module owns its phase machine.
- **`phases()` returns a graph with an `advance` policy** (`host | timer | either | auto`), not a flat list. This lets the client and server agree on *who* can advance each phase (retro `group` is host-only; AAR is strictly sequential) without the client hardcoding game knowledge. Closes Reviewer 3's "manifest is a flat list, backend is a graph" mirror-drift gap.
- **Host gameplay is first-class.** `HostAction` is the symmetric twin of `SubmitAction`. This is the fix for Reviewer 3's single biggest seam leak: retro's host-driven `group`/cluster phase and AAR host-curated reveals are *gameplay mutations that are neither a player submit nor a phase advance*. Without `HostAction` they were inexpressible without a core edit. The transport carries `host:submitAction` (§4.3); the gateway routes it to `HostAction`. `ActionCtx.isHost` is already available to `canAccept`.
- **Unified participant roster.** `participants` holds host + players with a `role`. Overrules the draft's host-excluded `players` map + separate `hostId`. Retro/AAR/social need the host to author cards, cluster, and be a votable target. `viewForParticipant(s, participantId)` (renamed from `viewForPlayer`) is uniform.
- **`score` is not in core state.** It lives in the module's opaque `game` (quiz only). Closes the "every participant carries a meaningless `score: number`" leak.
- **Opaque `outcome()`**, not `Standing[]`. Closes the leak where `room:ended` and `RoomSnapshot.standings` hardcoded a quiz shape retro/AAR cannot produce. `Standing[]` survives *only* inside the quiz module's `View`.
- **`secretSchema` separates sealed config from public config.** Structurally prevents answer keys / social guess-targets from reaching `viewForParticipant` — sealed config is passed to `canAccept`/`onApply` but never to projections. Closes Reviewer 3's "config-as-secret vs config-as-settings" gap; no longer relies on author discipline.
- **`canAccept` is the single authorization point.** Existence/ownership checks live there; `onApply` is pure and assumes validity. Makes the FSM-guard split explicit.
- **Scorer optional** (mandatory resolution): retro/AAR are non-competitive. No numeric-scoreboard assumption anywhere in core.

### 3.2 Engine implementation for MVP — direct mutation, NOT event sourcing

**Decision (overruling the draft, siding with Reviewer 2):** the MVP engine implements `onApply` as **direct state mutation behind the `GameModule` interface above**. We do **not** build `Command → DomainEvent → pure reduce → durable GameEvent log` in Phase 1.

Rationale: every payoff the draft cited for event sourcing (replay, audit, AAR timelines, durable log) is a **Phase 3+ feature**. Building and testing the event-fold machinery in MVP is pure cost with no MVP benefit and inflates the engine's test surface before the loop is validated. The plugin seam does **not** require event sourcing — `onApply` being *pure and synchronous* (§3.5) gives the same testability.

The `Command → DomainEvent → reduce` refactor is introduced **when the AAR-timeline / audit requirement actually lands** (Phase 3). The `GameModule` interface does not change when we do this; `onApply` simply starts emitting events internally. This is an explicitly scheduled internal refactor, not a rewrite.

### 3.3 Phase advancement & the double-fire guard

`AdvancePhase` can be triggered by the host (`host:advance`) **or** a server timer, per the phase's `advance` policy. These race. The draft hand-waved this.

**Decision:** `AdvancePhase` carries a **`phaseEpoch`** and is idempotent.

- The phase-epoch is `RoomState.version` captured when the current phase was entered (`phaseEnteredAtVersion`).
- When the server schedules the phase timer, the `setTimeout` closure **captures the epoch at scheduling time**.
- A host `host:advance` is translated to `AdvancePhase { phaseEpoch: <current> }` at dequeue time.
- `canAccept` **rejects any `AdvancePhase` whose `phaseEpoch !== current`** as a guarded no-op.
- Any successful advance **cancels the pending phase timer** and bumps `version`, invalidating the timer closure's captured epoch.

Result: a host tapping "next" at the deadline and the timer firing both produce an `AdvancePhase`; the first dequeued wins, the second is a no-op. No double-advance, no skipped phase. Closes Reviewer 1's "server timer vs host advance double-fire."

### 3.4 Design-pattern map

| Pattern | Where it applies |
|---|---|
| Strategy | `GameModule` — each game is a strategy plugged into the same engine loop |
| Factory + Registry | `register(module)` / `registry.get(id)` — the *only* extension point |
| State (FSM) | `phases()` graph + `phase` token + `canAccept` guards |
| Command | `Command` algebra; per-room serialized queue (§3.5) |
| Observer | snapshot broadcast: commit → project → notify subscribers |
| Template Method | engine loop (dequeue → canAccept → onApply → commit → persist → project → broadcast) is fixed; modules fill the holes |
| Memento | (Phase 3) snapshot/replay once the event log exists; **out of MVP** |

### 3.5 Concurrency & ordering model (REQUIRED before the engine is written)

This is a **§3 contract requirement**, not an implementation detail. The draft asserted "authoritative server" but never specified what makes it true. Closes Reviewer 1's single biggest correctness gap.

**Decision — per-room serialized command processing:**

1. **One in-flight command per room.** Each room has a **serialized command queue** (an async mutex / single-consumer loop). Commands for a room are processed strictly one at a time, FIFO, in arrival order.
2. **`onApply` and `canAccept` are pure and synchronous.** They perform **no I/O** (no `await`, no Redis, no Prisma). Enforced by the interface (no `Promise` return) and by review.
3. **All I/O happens outside the critical section, via an ordered outbox.** The reducer runs synchronously under the room lock and produces `(nextState, sideEffects[])`. Persistence (Prisma, Redis writes) is appended to a per-room **ordered outbox** drained after the lock releases, in commit order. The reducer never races a persistence `await`.
4. **`serverReceivedAt` is stamped at dequeue time**, not at socket-receipt time, and is the single authoritative clock for all windowing (§7.1).

Because the reducer never awaits, two players submitting "in the same tick" and a `host:advance` racing a `player:submitAction` are linearized by the queue — they cannot interleave reducer steps. `version` and module state cannot diverge between host and player views.

---

## 4. Realtime Layer

### 4.1 Process shape

`apps/realtime`: `http.createServer()` → `new Server(httpServer, { cors })`. Owns the room map (in-memory, Phase 1/2), the per-room command queues (§3.5), and the per-phase timers. Imports `@dpn/protocol` and `@dpn/game-engine`. See §2.1 for why standalone.

### 4.2 Room lifecycle, identity, and the race guards

**4.2.1 Mint.** An authenticated host creates a room. Realtime mints a **6-char room code** from a crypto RNG over an unambiguous alphabet (no `0/O/1/I`).

**Decision (room code):** 6 chars + crypto RNG. Splits the 4-vs-6 reviewer disagreement toward collision headroom and anti-guessing.

**Room-code reservation precedence (closes Reviewer 1's TOCTOU):** **Postgres `GameSession.code @unique` is authoritative for the session's entire lifetime.** The Redis `SETNX` reservation (Phase 3+) is only a fast-path cache; its TTL is **refreshed on host activity/heartbeat** so a long-running workshop lobby cannot have its code recycled. Mint order: generate → insert `GameSession` (the `@unique` insert is the real reservation; retry with a new code on conflict) → only then warm the Redis cache. A leaked/expired Redis reservation can never re-mint a code Postgres still owns.

**4.2.2 Player join.** A phone connects, picks a nickname. Realtime assigns a `participantId` and issues a `rejoinToken` (§4.4). The participant is added to the unified roster via a `Join` command.

**4.2.3 Host socket epoch (closes Reviewer 1's grace-replace vs disconnect race).** Every host socket binding is tagged with a monotonic **`hostEpoch`**. On host refresh, the new socket binds and advances `room.currentHostEpoch`. A disconnect handler from an **older** host socket **no-ops if `room.currentHostEpoch` has already advanced past its own epoch**. Ordering rule: **bind-new-before-cleanup-old**, guarded by epoch comparison — a stale disconnect can never tear down a freshly-attached host.

### 4.3 Wire contract (`@dpn/protocol`)

The transport carries **zero game-specific names.** This is a lint/review gate. (Closes Reviewer 3's `player:reaction` leak — see below.)

```ts
// Client → Server (intents)
interface ClientToServerEvents {
  // lifecycle
  'host:createRoom':  (p: { gameId: string; config: unknown }, ack: Ack<{ code: string; rejoinToken: string }>) => void;
  'player:join':      (p: { code: string; name: string; rejoinToken?: string }, ack: Ack<{ participantId: string; rejoinToken: string }>) => void;
  'session:rejoin':   (p: { rejoinToken: string }, ack: Ack<{ ok: boolean }>) => void;

  // gameplay — generic, symmetric
  'host:startGame':    (ack: Ack) => void;
  'host:advance':      (ack: Ack) => void;        // → AdvancePhase{phaseEpoch}
  'host:submitAction': (p: { payload: unknown }, ack: Ack<{ accepted: boolean; reason?: string }>) => void; // → HostAction
  'player:submitAction':(p: { payload: unknown }, ack: Ack<{ accepted: boolean; reason?: string }>) => void; // → SubmitAction

  // admin
  'host:kickPlayer':  (p: { participantId: string }, ack: Ack) => void;
  'host:closeRoom':   (ack: Ack) => void;
}

// Server → Client
interface ServerToClientEvents {
  'room:state':  (snap: RoomSnapshot) => void;   // the ONE authoritative channel
  'room:ended':  (p: { sessionId: string; outcome: unknown }) => void; // opaque, module-shaped
  'room:error':  (p: { code: string; message: string }) => void;
}

interface RoomSnapshot {
  code: string;
  gameId: string;
  gameVersion: number;
  version: number;            // matches RoomState.version
  phase: string;              // opaque token
  advance: 'host'|'timer'|'either'|'auto'; // who may advance THIS phase (from phases())
  deadlineAt: number | null;
  participants: Array<{ id: string; name: string; role: 'host'|'player'; connected: boolean }>;
  view: unknown;              // module View, already redacted for THIS participant
  // NOTE: no `standings`. Standings, if any, live INSIDE `view` for competitive games only.
}
```

**Seam fixes folded in (Reviewer 3):**

- **`player:reaction { emoji }` is deleted** from the transport. It was a game-specific event annotated "social pillar hook" — a direct violation of the acceptance test. Reactions become a `SubmitAction` payload validated by the social module's `actionSchema`. If we ever want truly cross-game ephemeral emotes, they get a *single game-agnostic* channel with no game semantics — not in MVP. **Review gate:** no game-specific noun may appear in `@dpn/protocol`.
- **`host:submitAction` added** — the missing symmetric half of player submit, so host-driven games have a transport.
- **`room:reveal` / `room:scoreboard` / `room:phase` are removed.** There is exactly **one** authoritative server→client gameplay channel: `room:state`. Reveal, scoreboard, and phase are all just fields/shape inside the module's `view`. This kills the per-module "which event do I emit?" branching the draft's redundant events invited.
- **`room:ended` carries `outcome: unknown`**, not `finalStandings: Standing[]`.

**Ack / acceptance semantics (closes Reviewer 1's ACK-vs-snapshot divergence):** the `accepted` boolean returned by `*:submitAction` is computed by the **same** `canAccept` decision (including the deadline rule in §7.1) that governs whether the action appears in the next snapshot. Ack and snapshot can never disagree, because both derive from one synchronous evaluation at dequeue time.

### 4.4 Reconnection — minimal for MVP, graceful later

**Decision (siding with Reviewer 2 on scope, Reviewer 1 on token security):**

**MVP (Phase 1):** a reconnecting socket presents its `rejoinToken`; if valid, it re-binds to its `participantId` and receives a **fresh full snapshot**. That is the entire reconnection story for MVP. **No presence-service grace timers, no host auto-pause/60s recovery, no idle-sweep in Phase 1.** A dropped player simply rejoins; an in-flight unsubmitted answer is lost, which is acceptable for a first playtest. `presence.ts` is **not** a Phase 1 line item.

**`rejoinToken` security (applies even in MVP — cheap, and a real bearer-capability hole otherwise; closes Reviewer 1):** the token is **not** a bare `HMAC(playerId+roomCode)`. Payload is `{ participantId, code, sessionNonce, exp }`, HMAC-signed with the realtime secret. Rules:
- **`exp`** scopes it to the room's expected lifetime (align with the guest-token `exp` discipline — the two token designs must be consistent; the draft's were not).
- **`sessionNonce`** is per-participant; **bumping it on kick/leave revokes all outstanding tokens** for that participant. A kicked player's old token no longer validates.
- Reject expired tokens; reject tokens whose `sessionNonce` ≠ the participant's current nonce.

**Phase 2+:** add the presence service — host disconnect auto-pause + 60s recovery (no auto-promotion in v1), player 30s grace, idle-room sweep. Polish layered onto a proven loop, not MVP gates.

**Host auth (MVP):** the realtime process assigns the host `participantId` + signed `rejoinToken` **at the socket handshake** (the authenticated NextAuth session cookie / bearer is presented on the handshake). **The `POST /api/rooms/:code/join` REST hop and `REALTIME_SHARED_SECRET` are deferred to Phase 3** (siding with Reviewer 2). The extra round-trip and cross-service shared-secret surface buy nothing for an anonymous phone typing a nickname. We introduce the REST pre-mint only when account-linking / pre-join validation actually requires it.

### 4.5 Broadcast cost, room ceiling, and coalescing

**Decision (closes Reviewer 1's O(players²) fan-out gap):**

- **MVP max room size: 40 participants.** Stated explicitly. The product wedge (a workshop / team trivia) fits comfortably; revisited only if a use case demands larger rooms.
- **Snapshots-only, but coalesced.** Full snapshots are sent **on phase change and on host actions**. During a high-churn collect phase (every player submitting an answer), we do **not** broadcast a full per-player snapshot on every submission. Instead we broadcast a lightweight **aggregate progress** (e.g. `{ submitted: 23, total: 40 }`) and send the full authoritative snapshot at the phase boundary (reveal). This avoids the O(players²) recompute-and-fan-out per answer.
- **Deltas remain deferred** and `version`-gated; brought forward only if rooms must exceed the 40-ceiling. "Full snapshots are simpler and correct" holds within the ceiling.

### 4.6 Scale path — honest framing

**Decision (overruling the draft's "scale is a config change," siding with Reviewer 1):**

- **Phase 1/2 rooms are explicitly non-durable across realtime restarts.** With a single instance + in-memory room map + in-process `setTimeout` timers, a node crash/redeploy drops every in-flight room. **Acceptable for MVP and stated plainly.**
- The Phase 3 Redis adapter fixes **cross-instance broadcast only.** It does **not**, by itself, migrate authoritative state or relocate timers.
- True multi-instance correctness is **materially more than "add the adapter."** Phase 3 therefore carries explicit tasks for: (a) a `RoomStore` adapter relocating authoritative state to Redis, (b) **timer durability** — persist `deadlineAt`, and on startup *rehydrate and reschedule* pending phase timers, and (c) a **room ownership / handoff** protocol (sticky-session ownership + takeover on node loss). We stop claiming the leap is trivial.

---

## 5. Data Model

### 5.0 Durability invariant (corrected — closes Reviewer 1)

**Postgres is authoritative at phase boundaries. Intra-phase live state is best-effort and is lost on a realtime restart in Phase 1/2.** The draft's "Redis is always reconstructable from Postgres" is **false mid-round** (the round hasn't been flushed yet) and is corrected to this narrower, true invariant. If stronger durability is needed later, switch the answer flush from once-at-round-end to incremental-on-receipt (Phase 3 option).

### 5.1 MVP schema — quiz-only (siding with Reviewer 2)

**Decision:** the baseline `init` migration is **quiz-only**. Putting retro/AAR/pack/tag tables in the baseline contradicts the plan's own "variability is JSONB, not schema" principle and risks rewriting a baseline we forbid rewriting. Retro/AAR tables ship in their **own migration when Phase 4 starts.** This also replaces the existing stub schema (`User` with only `id/email`, and the placeholder `GameSession`/`Player`/`Question` TODO models).

```prisma
// Identity (NextAuth)
model User              { id String @id @default(cuid()) /* + name, email, image, accounts, sessions */ }
model Account           { /* NextAuth PrismaAdapter */ }
model Session           { /* NextAuth database sessions */ }
model VerificationToken { /* NextAuth */ }

// Content bank (quiz)
model Category { id String @id @default(cuid()) name String @unique questions Question[] }
model Question {
  id         String   @id @default(cuid())
  categoryId String
  prompt     String
  choices    Json     // string[]
  correctIdx Int      // SEALED at runtime via secretSchema; never projected to players
  category   Category @relation(fields: [categoryId], references: [id])
}

// Sessions & results
model GameDefinition { id String @id /* "quiz" */ name String }
model GameSession {
  id        String   @id @default(cuid())
  code      String   @unique        // AUTHORITATIVE room-code reservation (§4.2.1)
  gameId    String
  hostId    String
  status    String                  // coarse lifecycle; module phase lives in Redis/memory
  createdAt DateTime @default(now())
  rounds    Round[]
  players   SessionPlayer[]
}
model SessionPlayer {
  id        String  @id @default(cuid())
  sessionId String
  userId    String?               // null for guests
  name      String
  score     Int     @default(0)   // quiz-specific durable tally; SET absolute (§5.3)
  @@unique([sessionId, name])
}
model Round {
  id        String   @id @default(cuid())
  sessionId String
  index     Int
  prompt    Json     // JSONB SNAPSHOT of the question at play-time — content edits never corrupt history
  flushedAt DateTime?               // §5.3 flush idempotency marker
  @@unique([sessionId, index])
}

// Generic durable per-action artifact (closes Reviewer 3's schema-special-casing leak)
model GameArtifact {
  id            String   @id @default(cuid())
  roundId       String
  participantId String
  kind          String                // "answer" | (later) "card" | "vote" | "response"
  payload       Json                  // module-owned shape
  createdAt     DateTime @default(now())
  @@unique([roundId, participantId, kind])  // makes a retried flush idempotent
}
```

**Decision (`Question` is content, not a root game concept):** retained from the draft. `Question` is pack content; `Round.prompt` is a **JSONB snapshot** so editing a question later never corrupts a past game's history.

**Decision (generic artifact table — siding with Reviewer 3, fix (b)):** durable per-action output is a **single generic `GameArtifact` table** with a `kind` + JSONB `payload`, not a quiz-shaped `AnswerSubmission` with `correct/points/latencyMs` columns. The quiz writes `kind:"answer"` rows; retro/AAR/social later write `kind:"card"|"vote"|"response"` rows — **with no new core migration.** This makes "adding a game adds zero core migrations" *actually true* for action-shaped games. Honest scope of the claim: games whose durable output is a per-action artifact need no migration; a future game needing a bespoke *relational* projection (e.g. a normalized retro board for SQL reporting) may add its own *additive* projection table — still zero edits to existing tables.

### 5.2 Redis ephemeral scheme (Phase 3+)

`room:{code}` (live `RoomState` cache), `roomcode:{code}` (fast-path SETNX reservation, TTL refreshed on host activity — subordinate to the Postgres `@unique`, §4.2.1), `deadline:{code}` (persisted phase deadline for timer rehydration, §4.6). **Not in MVP** — MVP keeps live state in memory.

### 5.3 Write-back flow & flush idempotency (closes Reviewer 1's double-scoring hole)

On round-end, **one** `prisma.$transaction`:

1. **Short-circuit on the marker:** if `Round.flushedAt` is already set, return immediately (idempotent retry).
2. Upsert `GameArtifact` rows for the round (the `@@unique([roundId, participantId, kind])` makes the insert idempotent).
3. **Set `SessionPlayer.score` to an ABSOLUTE value** computed from the sum of this session's artifact-derived points — **never `score += points`.** A cumulative `+=` double-counts on retry even when the artifact insert is a no-op. This was the draft's real bug.
4. Set `Round.flushedAt = now()` **inside the same transaction**, so any retry hits step 1.

Either guard (absolute SET *and* the `flushedAt` marker) independently prevents double-scoring; we use both.

---

## 6. Frontend

- **Routes:** host (`/host/[code]` — the "TV" view) vs player (`/play/[code]` — the phone). Both render purely from `room:state`.
- **Zustand as projection (corrects the existing flat store):** the store exposes exactly `applySnapshot(snap)` and (later) `applyPatch(patch)` as the **only** mutators of game truth. UI never sets game state directly. The current `src/store/game.ts` (flat `player/room/status` with a hardcoded `'lobby'|'game'|'finished'` enum and ad-hoc setters) is **replaced** — that hardcoded status enum is exactly the fixed-phase-enum mistake §3 rejects.
- **Client game-renderer registry mirrors the backend registry:** `clientRegistry.get(gameId)` returns the renderer for that game's `view`. The client reads `phase`, `advance`, and `deadlineAt` from the snapshot to decide whether to show a "next" button or an input affordance — it does **not** hardcode any game's phase semantics. Because `phases()` ships `advance` per phase (§3.1), the client derives affordances from the snapshot alone (closes Reviewer 3's manifest mirror-drift).
- **`cn()` is replaced** with `clsx` + `tailwind-merge` (the current naive `filter(Boolean).join(' ')` does not de-conflict Tailwind classes).

---

## 7. Game Modules

Each game is ONE module file implementing §3.1. No core edits.

### 7.1 Quiz (primary, competitive) — and the scoring window rule

- `configSchema`: categories, question count, per-question timer.
- `secretSchema`: the answer key (`correctIdx`) — sealed, never projected.
- Phases: `lobby → question → reveal → (loop) → final`, each with an `advance` policy (`question` is `timer` or `either`; `reveal` is `host` or `auto`).
- `scorer`: implemented (server-receipt-time-based).
- `View`: includes `standings` (quiz-only, inside the view — not in core).

**Deadline / scoring fairness rule (closes Reviewer 1's answer-after-deadline race):** an action is **in-window iff `serverReceivedAt <= deadlineAt`, evaluated at dequeue time** under the room lock — independent of which event-loop callback (timer vs submit) "won" the tick. Because `serverReceivedAt` is stamped at dequeue and the queue is serialized (§3.5), the decision is deterministic. The `accepted` ack and the snapshot use this identical decision (§4.3). Optionally, transport deadline and scoring cutoff are separated by a small fixed server grace (e.g. 150 ms) to absorb jitter — a single tunable, decided server-side. (See Open Question 1.)

### 7.2 Retro (non-competitive, host-driven) — the Phase-2 acceptance proof

**Decision (siding with Reviewer 3): Retro, not Social, is the Phase-2 acceptance test.** The draft's chosen second game (social superlative) is *player-only and player-shaped* — it avoids every seam leak and proves nothing. Retro is the adversarial case: it exercises **host gameplay actions** (`HostAction` for clustering), **non-competitive outcome** (no standings; `outcome()` = ranked themes + action items), and **host-as-participant** (host authors cards). If Retro builds with zero core edits, the seam is real.

- No `scorer`. `secretSchema` unused. Phases: `collect (players submit cards) → group (HOST clusters via HostAction) → vote → review`.
- `outcome()`: `{ themes: ..., actionItems: ... }` — opaque to core.
- Artifacts: `kind:"card"`, `kind:"vote"` rows in `GameArtifact`.

### 7.3 AAR (non-competitive, sequential, host-curated)

Strictly-sequential prompts gated by `advance:'host'`; host curates reveals via `HostAction`. `outcome()` = structured AAR record. No scorer.

### 7.4 Social "superlative" (competitive-ish, player-voted)

Votes target other **participants** (host is a votable target — needs the unified roster). The hidden "guess the number" variant's target lives in **`secretSchema`**, structurally barred from `viewForParticipant`. Reactions ride `SubmitAction`, not a core event.

---

## 8. Non-Functionals

- **Auth (corrected):** NextAuth + **PrismaAdapter + database sessions** + an OAuth provider (GitHub). **`CredentialsProvider` is removed** — the existing `authorize()` returns `{ id: "1" }` unconditionally, a live auth bypass. Guests get a signed guest token (with `exp`); the `rejoinToken` shares the same `exp` + `sessionNonce` discipline (§4.4).
- **Server-authoritative security:** clients send intents only; all state transitions and all windowing decisions happen server-side under the per-room lock (§3.5). Sealed config (§3.1) never crosses the projection boundary.
- **Room entropy:** 6-char crypto codes over an unambiguous alphabet (§4.2.1).
- **Sanitization:** all inbound payloads validated at the edge with **zod** (`configSchema`/`actionSchema`/`secretSchema`); nicknames and free text (retro cards) are length-bounded and HTML-escaped before projection.
- **Testing ladder:** (1) pure unit tests on each module's `canAccept`/`onApply` (pure + sync = trivially testable); (2) engine-loop tests asserting the §3.5 serialization invariant and the §3.3 epoch guard; (3) a scoring-window property test (answers at `deadline ± ε`); (4) a flush-idempotency test (run the round-end transaction twice, assert score unchanged); (5) one end-to-end socket test (host + 2 players, full quiz round).
- **Observability:** structured logging with **pino**; per-room correlation id; counters for commands/sec, queue depth, broadcast size.
- **Deploy topology:** `apps/web` (Next.js) + `apps/realtime` (Node) + Postgres; Redis at Phase 3. CORS locked to the web origin.

### 8.1 Dependencies to add (closes Reviewer 1 + 2's omission)

The first PRs must add deps the plan leans on but `package.json` lacks: **`zod`**, **`pino`**, **`clsx`**, **`tailwind-merge`**, and an HMAC/JWT lib (`jose` or `jsonwebtoken`) for guest/rejoin tokens. Remove the bogus **`"ui": "github:shadcn/ui"`** dependency (currently in `devDependencies`) and run `shadcn init` properly. Phase 3 adds `@socket.io/redis-adapter` + `ioredis`.

---

## 9. Phased Roadmap

### Phase 0.5 — Walking Skeleton (NEW; siding with Reviewer 2) — target ≤ 3 days

A playable quiz **before** any platform scaffolding. In the **existing `dpn/` tree (no monorepo move yet)**:

- [ ] `dpn/realtime/` **sibling folder** (not a workspace package yet) — a standalone Node Socket.IO process importing shared TS by relative path.
- [ ] One **hardcoded 3-question quiz** behind the §3.1 `GameModule` interface, using **direct state mutation** (no event log).
- [ ] Host screen + one phone, **full-snapshot broadcast**, redacting **only the answer key**.
- [ ] No Postgres, no Redis, no rejoin grace, no guest REST hop, no monorepo move.
- **DoD:** one quiz round is playable locally. **Out of scope, explicitly:** event log, projection ceremony beyond the answer key, reconnection grace, Redis, monorepo migration.

### Phase 0 — Cleanup & correctness (small, independent PRs — NOT one mega-PR)

Split per Reviewer 2 (the draft's single "seven-change PR" is unreviewable):
- [ ] **PR-A (mergeable today):** delete `src/app/api/socket/route.ts` + `src/types/next.ts` + the `lobby`/`game` stub pages; replace `cn()` with `clsx`+`tailwind-merge`; drop `"ui":"github:shadcn/ui"`, run `shadcn init`; add `zod`, `pino`.
- [ ] **PR-B:** auth correctness — remove `CredentialsProvider`, add `PrismaAdapter` + GitHub provider + database sessions.
- [ ] **PR-C:** quiz-only Prisma schema (§5.1) + Prisma client singleton + init migration.
- [ ] **PR-D:** `@dpn/protocol` + `@dpn/game-engine` contracts (§3.1, §4.3).

### Phase 1 — Real quiz on the platform (the MVP)

Dependency order (parallelizable lanes noted): **contract → QuizModule → gateway/roomManager → store/SocketProvider → renderer/UI kit → persistence → tests.** Off the critical path, run in parallel: **auth (PR-B), UI cleanup, and content curation.**
- [ ] QuizModule (`canAccept`/`onApply`/`viewForParticipant`/`scorer`/`outcome`/`secretSchema`).
- [ ] Realtime gateway: per-room **command queue (§3.5)**, **phase-epoch guard (§3.3)**, **host-epoch guard (§4.2.3)**.
- [ ] Frontend: replace `src/store/game.ts` with the projection store; host + player renderers.
- [ ] Persistence: round-end flush with **absolute-SET score + `flushedAt` marker (§5.3)**.
- [ ] `rejoinToken` with `exp`+`sessionNonce`; minimal reconnect (re-bind + fresh snapshot).
- [ ] **Local-dev deliverable:** `docker-compose` (Postgres only), committed `.env.example`, a root `dev` script (`concurrently`) running web + realtime. **DoD: clone → one command → playable quiz locally.**
- [ ] **Content deliverable (owned, parallel):** curate + review **30–50 vetted MCQs across 5 categories**, with a quality gate. The trivia bank is the product wedge; a thin/garbage bank makes the playtest uninformative regardless of architecture.

### Phase 2 — Prove the seam

- [ ] **Monorepo migration happens HERE, not first** (siding with Reviewer 2): move `dpn/ → apps/web`, promote the sibling realtime + shared TS into `apps/realtime` + `@dpn/*` packages — *after* a quiz already runs, so the migration carries no gameplay risk.
- [ ] **Acceptance test: implement RETRO** (§7.2) with **zero core edits.** This is the real proof (host actions + non-competitive outcome + host-as-participant). If anything in core must change, the seam failed and we fix the contract, not the game.
- [ ] Add presence service: host auto-pause/60s recovery, player 30s grace, idle sweep.

### Phase 3 — Scale & durability

- [ ] Redis broadcast adapter (`@socket.io/redis-adapter`).
- [ ] `RoomStore` adapter (state → Redis), **timer rehydration** (reschedule from persisted `deadlineAt`), **room ownership/handoff** (§4.6).
- [ ] Introduce `Command → DomainEvent → reduce` internally + durable event log (enables replay/audit/AAR timelines) **behind the unchanged `GameModule` interface** (§3.2).
- [ ] REST guest-token pre-mint + `REALTIME_SHARED_SECRET` (only now, tied to account-linking).
- [ ] Deltas if rooms must exceed the 40-ceiling.

### Phase 4 — AAR / Social / packs

- [ ] AAR + Social modules.
- [ ] Retro/AAR relational projection tables (their own additive migration) + content packs/tags.

### Phase 5 — Polish

- [ ] Spectator mode, rich AAR export, admin content tooling, larger rooms with deltas.

**MVP cut line:** Phase 0.5 is the first-playable proof; **Phase 1 is the MVP.** Everything from Phase 2 on is platform/scale/breadth.

---

## 10. Immediate Next Steps (the first PR — PR-A only)

Per Reviewer 2, the first PR is **only the trivially-mergeable cleanup**, not the whole platform:

1. Delete `src/app/api/socket/route.ts` (dead Pages-API handler under App Router — cannot host Socket.IO).
2. Delete `src/types/next.ts` (only that dead file used `NextApiResponseServerIO`).
3. Delete the `src/app/lobby` and `src/app/game` stub pages.
4. Replace `src/lib/utils.ts` `cn()` with `clsx` + `tailwind-merge`.
5. Remove `"ui": "github:shadcn/ui"` from `package.json`; run `shadcn init` properly.
6. Add `zod` and `pino` to dependencies.
7. Open follow-up PRs B/C/D (auth, schema, contracts) — **separately.**

The auth bypass, schema rewrite, and contracts land in their own reviewable PRs. The monorepo move is **last** (Phase 2).

---

## Open Questions / Decisions Deferred (human call needed)

These are genuinely judgment calls, not hand-waves I can close unilaterally:

1. **Scoring-window grace size.** §7.1 supports a fixed server-side grace between transport deadline and scoring cutoff (to absorb mobile jitter). Is the right value ~150 ms, or do we want *zero* grace (strict `serverReceivedAt <= deadlineAt`) for the first playtest and tune from real latency data? **Recommendation:** ship strict for Phase 0.5/1, instrument latency, decide the grace from data.

2. **OAuth provider for the wedge audience.** The plan assumes **GitHub** (dev-trivia audience). If the first playtest audience is broader/non-developer, Google may convert better. **Recommendation:** GitHub for the dev-trivia wedge; revisit if the audience widens.

3. **Max room size of 40.** Chosen for the workshop/team-trivia wedge and to bound fan-out cost without deltas (§4.5). If a target use case is "all-hands of 150+," we must bring deltas forward into Phase 1 rather than Phase 3. **Needs a product call on the largest room we must support at launch.**

4. **Host-as-player in the quiz.** The unified roster *allows* a host to also play, but the quiz currently models host = TV/non-participant. Do we want a "host also answers from a second device" mode at launch, or is host-runs-the-TV sufficient for v1? **Recommendation:** TV-only host for v1; the roster supports the other mode later with no contract change.

5. **Intra-round durability.** §5.0 makes Postgres authoritative only at phase boundaries; a mid-round crash loses acknowledged-but-unflushed answers. Fine for a casual playtest. If we run high-stakes / scored sessions where losing a round is unacceptable, we move to incremental-on-receipt flushing (a Phase 3 option) earlier. **Needs a call on acceptable data-loss for the first real-stakes use.**
