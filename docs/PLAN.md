# SnartSáhkku Server — Design Plan

**Status:** plan document, no code yet.
**Stack:** Python 3.12+, FastAPI, PostgreSQL 16. Repo: `larsnygard/snart-sahkku-server`.
**Companion client:** [snart-sahkku](https://github.com/larsnygard/snart-sahkku) (PWA,
`js/engine.js` referee, `js/online.js` + `net/` iroh-wasm, `js/remote.js` HTTP engine
interface, SPG-V1 notation, S-UCI 1.0 protocol — see its `docs/SPG.md`, `docs/SAHKKU-UCI.md`).

Guiding principle taken from the existing remote-engine design: **the referee is the
source of truth, the clients are transports.** The app already refuses engine moves that
are outside its own legal pool; the server extends the same idea to the whole rated
ladder: no result counts that the server referee cannot replay and verify.

---

## 1. System overview

```
+-----------------------------+          +----------------------------------+
| SnartSáhkku PWA (browser)   |          | snart-sahkku-server              |
|  engine.js (referee)        |  HTTPS/  |  FastAPI                         |
|  profile.js + keypair (new) |--WS----->|   - accounts / auth (JWT)        |
|  lobby.js / chat            |  REST    |   - pairing & rated-game manager  |
|                             |          |   - referee (port of engine.js)   |
|  iroh Net (wasm) ----------->---+      |   - Elo / ratings / ladders       |
|    chat rooms (P2P gossip)  |          |   - tournament manager            |
|    casual games (P2P)       |          |   - SPG archive                   |
+-----------------------------+          |   - Postgres (SQLAlchemy+alembic) |
                                         |  iroh sidecar (Rust daemon):     |
                                         |   - own relay node (network hub) |
                                         |   - server endpoints: DM channel,|
                                         |     roster beacon, game relay    |
                                         +----------------------------------+
                                         External: sahku_ai.server (NN engine)
                                         used for practice, analysis, fair-play
                                         audits — never as a player.
```

Three play modes, clearly separated:

| Mode | Transport | Dice | Rating |
|---|---|---|---|
| CPU games | local / remote engine (exists) | client | not rated |
| Casual P2P | iroh gossip rooms (exists) | host, committed-reveal (v2) | not rated |
| **Rated server games** | **server WebSocket channel** | **server** | **Elo** |

The client decides which channel carries a game; the server never touches P2P rooms.

## 2. Seamless UX: how a match starts

Players see **one** button: *Spel mot spelar / Play a person*.

1. Player is signed in (session JWT) and connected to the server WS
   (`/ws?token=<jwt>`) with intents: `lobby`, `chat`, `matchmaking` (toggles).
2. The client continuously syncs its **server roster** into the local iroh lobby:
   every server-online player is injected into the lobby list as an entry
   `{name, avatar, rating, source: "server", handle}`. From the player's point of
   view the lobby is one list of people, wherever they live.
3. **Challenge flow** (seamless, one action):
   - Challenge a `source:"server"` entry → client sends `match.challenge{handle}`
     over the server WS.
   - Challenge a P2P entry (iroh node-id) → existing gossip flow.
   - Quick-match → `match.join_pool{time_control}`; server pairs two pool players
     (rating window widens with wait time: ±100 → ±200 → ±400 → open).
   - If both players are in the **same iroh room** when a server match is agreed,
     the client offers the pair: *"same room — play P2P casual, or rated via
     server?"* Default: rated (server). The room is used for the pre-game chat,
     so it feels continuous.
4. The game opens in the **same board UI** as today. The only visible difference
   for rated games is a shield icon + "server-rauda terningar" (server-rolled
   dice) in the bar.

Chat: P2P gossip rooms remain the chat transport (zero server dependency, works
when the server is down). Server DMs (`/ws` `dm` channel, `dm.send{handle, text}`)
are added so you can message any roster entry — including people you share a room
with. Same chat bubble UI, transport picked per-contact.

## 3. Transport & API surface

### REST (FastAPI, OpenAPI at `/api/v1`)

```
Auth:
POST /api/v1/auth/register      {handle, display, public_key, alg, avatar, lang, proof}
POST /api/v1/auth/challenge     {handle} -> {nonce, ts, expires}
POST /api/v1/auth/verify        {handle, signature} -> {jwt, player}
POST /api/v1/auth/password/login {handle, password} -> {jwt}   (recovery only)
POST /api/v1/session/refresh    {jwt} -> {jwt}
GET  /api/v1/players/{handle}                                    (public profile)
GET  /api/v1/players?online=true&limit=200                       (roster sync)
PATCH /api/v1/me                {display, avatar, lang}
POST /api/v1/me/key-rotate      (proof by old key; keeps rating & history)

Ratings & history:
GET  /api/v1/ratings/{handle}         {elo_all, elo_blitz, games, w/d/l, peak, curve?from=}
GET  /api/v1/games?player=&open=true  (finished + adjourned games to resume)
GET  /api/v1/games/{id}               SPG text + metadata + chain head
POST /api/v1/games/{id}/import        (import a finished P2P game, optional)

Ladder & tournaments:
GET  /api/v1/ladder?period=week&variant=all
GET  /api/v1/tournaments                          list (state, format, seats)
POST /api/v1/tournaments/{id}/join | /quit
GET  /api/v1/tournaments/{id}/state               standings, live pairings, my next game
POST /api/v1/tournaments                        (organizer scope; v2: web lobby UI)

Admin / fair play (organizer/admin role):
GET  /api/v1/admin/games?flagged=true
POST /api/v1/admin/games/{id}/verdict  {accepted|voided|sanction}
POST /api/v1/admin/players/{handle}/flag
```

### WebSocket `/ws?token=<jwt>` — one connection, JSON frames

Envelope on every frame:

```json
{ "type": "game.move", "gid": "...", "seq": 17, "ts": 1712345678.9,
  "payload": { ... }, "sig": "<player signature over canonical payload>" }
```

Channels/topics multiplexed over the socket:

| type | payload | notes |
|---|---|---|
| `presence.state` | roster delta (up/down, rating) | feeds the lobby merge |
| `lobby.chat` | `{room, text}` relay (fallback) | only used when P2P gossip fails; rate-limited |
| `dm.send` / `dm.recv` | `{peer, text}` | signed by sender |
| `match.join_pool` / `match.leave_pool` | `{tc}` | time controls: `classical 30+30`, `blitz 5+3` |
| `match.challenge` / `match.accept` / `match.reject` | `{handle, tc}` | accept opens a game room |
| `game.state` | full state snapshot (S-UCI FEN + rolls + move list + chain head) | on (re)connect and after gaps; mirrors the snapshot repair the P2P code already does |
| `game.roll` | `{roll_id, commit, faces, sig}` | faces revealed at turn start, § 5 |
| `game.move` | `{uci_move \| pass \| reroll_request \| resign}` | server validates against `legalMoves`, advances per S-UCI turn lifecycle (§ 6 doc), emits next `game.roll` on reroll |
| `game.end` | `{result, termination, spg_url, chain}` | signed by server |
| `tour.pairing` | `{tid, opp, board, tc, color}` | auto-opens match |
| `sys.notice` | text, i18n key | |

`seq` is per-`gid` monotone; the client stores `(gid, seq)` in localStorage,
reconnects with `{gid, ack_seq}` and the server replays missed frames.
Reconnect semantics deliberately mirror the P2P fixes from October (retry,
snapshot-on-request, self-heal timer) — reuse that client-side state machine.

## 4. Identity: key structure

**Model: account = Ed25519 keypair. No passwords in the hot path.**

- `handle` (required): 3–20 chars, `[a-z0-9._-]`, unique, **reserved
  `admin/owner/system/root`**. Stable public ID (profile URLs, SPG headers).
- `public_key`: Ed25519 (WASP/`ed25519-pkcs8` B32, iroh-compatible representation).
  The **same key** is used for iroh node identity, server auth and signing — one
  identity per device-profile.
- Secret key: generated in the browser with WebCrypto
  (`crypto.subtle.generateKey('Ed25519')` — Chrome/Edge now, Safari 17+;
  fallback: `noble-ed25519` bundled, vendored + SRI). Stored in
  `localStorage` + exportable as a self-contained recovery file
  `sahkku-identity-<handle>.json` (encrypted with XChaCha20 under
  Argon2id(KDF(password)) — `zip.js` already in repo for packaging).
- **Registration:** `POST /auth/register` with public key + proof-of-possession.
  Email verification is **optional** (SMTP on snart.com): only gates
  handle recovery, not play. Handles are claimed first-come; dispute = admin.
- **Login:** server sends `nonce`; client signs
  `"sahkku-login-v1\n" + handle + "\n" + nonce + "\n" + server_pubkey` and
  gets a **JWT** (EdDSA, 15 min, `player`/`organizer`/`admin` roles) used for
  REST + WS. Refresh token (rotating, 30 d) in localStorage.
- **Multi-device:** one keypair per player, moved by the encrypted export file
  (v1). Device-scoped sessions (each device signs challenges with the imported
  key). Key rotation supported (`/me/key-rotate`) with old-key proof — a stolen
  cookie alone cannot take over an account: the signature challenge never
  leaves the device.
- **Legacy P2P nodes:** the PWA already generates a random `sahkku.uid`; on
  first sign-in that node key can be adopted as the account key, so a player's
  iroh node-id **becomes** their server handle identity — this is what makes
  "the same person in the room and on the ladder" verifiable.
- **Server identity:** its own Ed25519 keypair, pinned in the client
  (`sahkku-server_pubkey` constant + `/api/v1/meta` for updates), used to sign
  rolls, game lifecycle events and standings (§ 5).

Key material is kept out of Postgres except public keys. No 2FA in v1; the
recovery file is the backup story.

## 5. Game integrity & anti-cheat (rated games)

Threats: (1) fake dice, (2) fake moves, (3) engine assistance.

### 5.1 Dice — verifiable server rolls (v1) + commit-reveal (v2)

Sáhkku has **no hidden information** (both sides see all dice faces), so the
fairness requirement is only: *the roll must be unpredictable to both players
at the moment of the throw, and provably fixed afterwards.* v1 server-rolling
meets that fully; no cryptographic dice are needed for rated games.

v1 — server-rolled, signed:

1. At the start of each turn the server draws
   `getrandom(os.urandom)` → 3 faces, records
   `roll_id = H(gid ‖ turn_no ‖ faces)`.
2. Signs the canonical roll record `R = (gid, roll_id, faces, ts)` with the
   server key; both players receive faces + signature simultaneously over the
   shared `gid` stream (no side gets faces early — same push, same channel).
3. Every roll signature lands in the game's **hash chain** (§ 5.3). After the
   game, anyone can check every roll was issued by the server key before the
   replies: the audit record is self-contained.
4. Server RNG auditing: the server publishes a daily
   `H(salt_d ‖ seed_chain_d)` header; on request, revealing day *d* lets players
   verify past rolls were drawn from a chain fixed **before** the games
   (seed-commitment). Cheap, one cron line.

v2 (for P2P casual games, optional): client-side **commit-reveal** —
the throwing player publishes `sha256(faces ‖ nonce)` to the room gossip,
reveals `faces ‖ nonce` with the first move of the turn; the receiving client
validates the commitment before accepting the move. Mirrors the SPG `omkast`
numbering so imported games keep their fairness record.

### 5.2 Moves — server is referee

- Server port of `js/engine.js` (Python, in `app/ref/`): legality, FEN, turn
  loop, capture/prison/king logic. Port is mechanical; ported tests = **golden
  fixtures** from the JS engine's 374-test suite (JSON in/out, run in pytest).
- Incoming `game.move` must be in `legalMoves(state, side, active_die)` or a
  legal keyword (`pass`, `reroll_request` only when X-unusable, `resign`).
  Same protocol discipline as S-UCI § 7: one rejection with `error`, a second
  violation → game loss on appeal.
- Every accepted move is appended to the **game hash chain**:
  `entry = (seq, actor, frame, prev_hash)`, `hash = sha256(canonical_json(entry))`,
  genesis = `(gid, players, opening seed commit, tc)`. The final SPG header gains
  `[Chain "<head-hash>"]` + `[ServerKey "<pubkey>"]` (SPG allows unknown tags —
  older readers ignore them; chain validation is a viewer feature).
- Client keeps the local referee too: a server frame outside the local legal
  pool is refused and flagged (`/admin/games/{id}/flag`) — same "appen er
  dommaren" rule as the remote-engine interface, now symmetric.
- Replay = the SPG itself; the chain binds players, rolls, moves, result and
  clocks into one verifiable record. Ratings are computed **only** from
  server-replayed games.

### 5.3 Engine assistance (the real cheat vector)

Detection, not prevention (a player with a board can consult anything):

- One move per turn per session; bind JWT→IP/ASN loosely and flag anomalies
  (multi-account from one IP: same-IP pairings auto-blocked).
- Move-time profile: rated games log per-move think time; sub-1 s moves on
  complex positions over many games → fair-play queue.
- **Fair-play audits:** flagged games replayed against the NN engine
  (`sahkku_ai.server`, the existing remote interface — `SAHKKU_ENGINE` kit in
  snart-sahkku). High centerity over N games → label `fairplay:"review"`,
  admin verdict voids games with Elo restoration. Labels are public,
  deniable-until-confirmed.
- Rating floor for public ladders (e.g. 10 games) + provisional marking.
- Time controls enforced server-side (clock in the referee, increment;
  flag → loss). Adjournment: stored state + chain resumable 7 days.

## 6. Ratings — Elo

- **Glicko-2 in Postgres** (glicko2 math in `app/rating.py`, ~150 lines).
  Stores μ, φ, σ; derives display Elo = `1737.1*μ/ln(10)+1500`.
  Why: per-game Elo ignores draw-by-timeout and inactivity decay; Glicko-2
  gives rating uncertainty for matchmaking (pool window uses φ) and
  auto-decay via a nightly cron (`rating_period`, 7 d) — no extra service.
- Columns on `player`: `elo_blitz` (5+3), `elo_rapid` (20+10) —
  **separate per time control**, provisional until 10 games. Ladder =
  per-TC, per-period (week/month/all).
- Rated game → result `1-0 / 0-1 / ½-½` (draw rules: material deadlock rule
  to be confirmed against the sahkku.no rule set before implementation —
  v1 ships with draws only by agreement/timeout; verify with Lars + the
  374-test fixture corpus).
- Rating change applied inside the `game.end` transaction (chain write +
  rating update + tournament scoring atomically).
- Anti-collusion for pairing: rating window + same-IP/cluster blocking +
  pool fairness (least-recent-pairing preference).

## 7. Tournaments

Two kinds, both server-refereed so all games get chain + Elo:

**v1 — Ladder / arena cycles (simplest, matches pool matchmaking):**
- Weekly/monthly *kappløp*: everyone in pool; server auto-pairs on demand
  (Swiss-style: rating-nearest, no rematches within period). Standings via
  `GET /ladder`. Points: win 2, draw 1; Elo tiebreak. One cron job, no
  bracket code.

**v2 — Structured events** (round-robin & single/double elimination):
- Tables `tournament(tid, name, format, tc, state, min_elo, max_games_day)`,
  `tour_player(tid, handle, seat, status)`, `tour_round(tid, n, pairing json)`.
- State machine: `signup → active → finished`. `advance_round(tid)` runs
  after each `game.end`: RR uses tablebase pairing; ELIM seeds winners.
  A paired game auto-opens a match (both notified; no-show timer 10 min →
  forfeit, 3 no-shows → ejected).
- Tiebreaks: Sonneborn-Berger over SPG results (compute from stored games).
- Organizer role (self-declared) can create; admin approves public events.
- UI phase: tournament tab in the PWA lobby (start simple: list + join +
  standings from the REST above).

## 8. iroh strategy — answer to the design question

**Keep P2P exactly as-is for casual games and chat. Server does NOT proxy
player game traffic.** The server *does* join the iroh network, as a
first-class peer, with two jobs:

1. **Own relay node.** Self-hosted `iroh-relay` on snart.com (Rust binary,
   static, ~10 MB RAM). Client preset = own relay + one preset fallback relay
   for resilience. `net/src/lib.rs` gains relay-config injection
   (`Net::new_with_relays(addrs)`); PWA passes server-provided relay URLs from
   `/api/v1/meta`. Result: P2P traffic stays on infrastructure we run, E2E
   encrypted, zero plaintext through the app server.
2. **Server iroh endpoint (sidecar daemon, Rust, not inside FastAPI):**
   - `sahkku-server` joins the **main public room** (seed `main`) as a
     *roster beacon*: it announces `{server_pubkey, online_handles, relay}`
     on a 30 s gossip beat. Every client in the room merges server-online
     players into the same lobby list — this is the seamlessness mechanism
     that works even for players not using the web API. (WS roster sync is
     the richer path when the socket is up; both merge client-side.)
   - **DM channel:** clients already have `endpoint.connect(node_id)`;
     server exposes an ALPN (`sahkku-dm/1`) accepting signed DM frames from
     any player (e.g. offline notices: "Magny utfordrar deg" delivered next
     P2P session). v1.5 — nice-to-have, not a launch blocker.
   - **Relay fallback for rated games (v2):** if a rated pair has no P2P
     path, game frames can ride their existing relay-connected endpoints via
     server-brokered connection — server relays frames (E2E encrypted between
     players? no — server is referee, so it sees them anyway) → not worth the
     complexity vs one WS per player. Decision: keep WS.

FastAPI↔sidecar: `unix://` socket, small JSON protocol (`roster.publish`,
`dm.deliver`, `meta.relay_status`). Deployment: one VM — nginx, uvicorn
(FastAPI), iroh-relay, iroh-sidecar, Postgres; systemd units.

## 9. Remote engine reuse

The existing `js/remote.js` + `sahkku_ai.server` HTTP interface stays exactly
as is (app-as-referee, bearer key). Server never proxies player moves through
it. Reuse points: (a) fair-play audits call it from the server in the same
protocol style (`POST /v1/move {fen}`); (b) players keep using it for
practice; (c) a future "server engine for analysis" exposes the same API with
a scoped, game-bound token — no new protocol to invent.

## 10. Database schema (PostgreSQL 16, SQLAlchemy 2 async + asyncpg, alembic)

```sql
players(handle text PK, display text, avatar text, lang text,
        pubkey text UNIQUE NOT NULL, kdf text, email text, smtp_verified bool,
        role text DEFAULT 'player',              -- player|organizer|admin
        created timestamptz, last_seen timestamptz,
        flag text,                               -- fairplay labels
        banned bool DEFAULT false)

sessions(jti uuid PK, handle text REFERENCES players,
         refresh_hash text, issued timestamptz, expires timestamptz,
         ip inet, rotated_from uuid)

ratings(handle text REFERENCES players, tc text,     -- 'blitz'|'rapid'
         mu double, phi double, sigma double,
         games int DEFAULT 0, peak int, streak int,
         PRIMARY KEY (handle, tc))

games(gid uuid PK, kind text,          -- rated|p2p_import|tour
      tid uuid NULL, tc text, board int NULL,
      white text, black text,          -- Menn / Giera
      state jsonb,                     -- last referee state (FEN + rolls + moves)
      fen text, chain_head text, server_pubkey text,
      result text, termination text, rated bool,
      elo_w int, elo_b int,            -- delta at settlement
      spg text,                        -- final SPG-V1 (with [Chain] tags)
      opened timestamptz, opened_by text,
      closed timestamptz, closed_by text,
      flagged bool, verdict text)      -- NULL|accepted|voided|sanction

game_entries(gid uuid REFERENCES games, seq int, actor text,  -- w|b|server
             frame jsonb, prev_hash text, hash text,
             ts timestamptz, nonce bigint UNIQUE,
             PRIMARY KEY (gid, seq))

rolls(gid uuid, turn_no int, roll_id text, faces text,
      sig text, ts timestamptz, PRIMARY KEY (gid, turn_no))

tournaments(tid uuid PK, name text, format text,   -- ladder|rr|elim
            tc text, state text, min_elo int, max_elo int,
            organizer text, created timestamptz, finished timestamptz)
tour_player(tid uuid, handle text, status text, wins int, draws int,
            losses int, points int, tiebreak int, PRIMARY KEY (tid, handle))
tour_round(tid uuid, n int, pairing jsonb, PRIMARY KEY (tid, n))

pool(handle text PRIMARY KEY REFERENCES players, tc text, since timestamptz)
follows(follower text, followee text, PRIMARY KEY (follower, followee))
```

- `alembic` migrations; `psql` dev DB.
- Postgres **partitioning** on `game_entries` at ~10 M rows (by gid hash) — v2.
- Backups: nightly `pg_dump` + WAL-G later.
- Pseudonymity note: public key + handle is all a public profile has; email
  nullable; GDPR = `POST /me/delete` → anonymize rows (drop keys, keep
  results), documented job.

## 11. Server internals (FastAPI app layout)

```
app/
  main.py            FastAPI factory, lifespan (pool, sidecar client, cron)
  settings.py        pydantic-settings (DSN, keys, relay urls, tc presets)
  api/auth.py  players.py  games.py  ladder.py  tours.py  admin.py  meta.py
  api/ws.py          /ws: auth, channel router, per-game actor supervision
  core/security.py   Ed25519 verify, JWT (PyJWT EdDSA), rate limits
  core/db.py         async engine, session deps
  domain/enums.py    frames, results, tc registry
  ref/engine.py      referee (ported from js/engine.js)
  ref/fen.py  ref/chain.py  ref/spg.py (SPG-V1 writer)
  games/hub.py       GameActor (see below)
  games/dice.py      RNG + seed-chain + signing
  games/pairing.py   pool matcher (rating window, fairness)
  rating/glicko2.py  rating.py
  tours/engine.py    pairings, standings, tiebreaks
  jobs/decay.py  audit.py  backup.py (APScheduler in-process)
  sidecar/client.py  unix-socket client to iroh daemon
tests/               pytest + golden fixtures from snart-sahkku (engine, spg, suci)
                     pytest-asyncio ws integration (two fake clients vs GameActor)
```

- **GameActor** per live game: single asyncio task owning state, inbox queue,
  clock timers. Guarantees total order without DB races; writes entries +
  rating in one transaction. State survives actor restart (reload FEN +
  `chain_head` + replay tail).
- **Auth middleware:** JWT dep; WS auth at handshake; all game frames
  signature-checked (payloads are canonical-JSON, signed, per § 3) — the
  socket is transport, the signature is the authority (so a NAT/proxy can't
  forge moves, and replays are caught by `seq`+`nonce`).
- **Rate limits:** slowapi (redis-free; Postgres token buckets for DM/chat).
- **OpenAPI** doc at `/api/v1/docs` = the contract for the PWA client work.
- **Canonical JSON:** `json.dumps(separators=(',',':'), sort_keys=True, ensure_ascii=False).encode()`
  pinned in one function, mirrored in client (`sahkku.json.v1` rule), so
  signatures are byte-stable.

## 12. Client-side changes in snart-sahkku (the integration surface)

1. `js/keys.js` (new): Ed25519 generate/import/export/sign (WebCrypto +
   noble fallback), identity file handling.
2. `js/profile.js`: add `pubkey`, `handle`, `jwt` (memory + refresh token in
   localStorage); avatar pool unchanged.
3. `js/server.js` (new): REST + WS client (auto-reconnect, `seq` ack, replay),
   frame router; same retry/self-heal style as `js/online.js`.
4. `js/lobby.js`: merge server roster into the lobby list; challenge routing by
   entry source; chat transport picker per contact.
5. `js/main.js`: rated game mode = server channel drives dice/moves through the
   existing turn loop (the engine code path for remote engine already separates
   referee from provider — rated mode slots in beside `remote.js`).
6. `net/`: `new_with_relays`, roster-beacon listener, later DM ALPN.
7. `sw.js`/deploy: `sendserver.sh` on snart.com (same pattern as `sendsahkku.sh`).

## 13. Deployment (snart.com, matches existing infra)

- VM on proisp (same box family as snart.com services). systemd:
  `sahkku-api.service` (uvicorn, 2 workers, unix socket),
  `sahkku-iroh.service`, `iroh-relay.service`, `postgresql@16`.
- nginx: TLS on `sahkku.snart.com` (`/api/v1` → uvicorn, `/ws` → uvicorn
  upgrade, relay on `:4433` QUIC + `/relay` WebSocket).
- Secrets: `/etc/sahkku-server.env` (DB DSN, server Ed25519 seed, JWT kid,
  optional SMTP). Repo contains `deploy/` (unit files, nginx conf,
  `sendserver.sh`).
- Migrations run on deploy (alembic, locked). Monitoring: `/api/v1/healthz`,
  journald, simple daily digest to plan@snart.com.

## 14. Open questions before coding

1. **Draw rules for sáhkku** (material deadlock / repetition): the SPG spec has
   no draw termination — confirm with Lars; affects Elo + tournament points.
2. **Relay hosting:** own relay on snart.com VM (recommended) vs pure preset
   relays — decide during P0 (bandwidth estimate: 2 games/day * 30 min * ~2 KB/s
   ≈ negligible; gossip lobby is the main load).
3. **Handle namespace:** reserve `admin/owner/system/root`? (proposed yes).
4. **Email requirement:** launch without email, recovery via key file — confirm.
5. **Rating math:** Glicko-2 (proposed) vs plain Elo — confirm before schema
   freeze.
6. **Time controls:** blitz `5+3`, rapid `20+10` proposed; sáhkku turns are
   multi-move, clock per-move-batch semantics need a UX pass.

## 15. Milestones

| P | Deliverable | Gate |
|---|---|---|
| **P0** | Repo scaffold, FastAPI + Postgres, alembic, healthz, CI (pytest), deploy skeleton + own relay running | relay ping green from PWA branch |
| **P1** | Identity: register, challenge-login, roster endpoint, WS presence | 2 browsers logged in by key |
| **P2** | Rated match MVP: pool pair, GameActor, server dice + signatures, referee port with **golden fixtures from all 374 JS engine tests**, WS game loop, hash chain, SPG export with `[Chain]` | two players play a rated game to completion; verifier script validates chain + SPG replay |
| **P3** | Ratings: Glicko-2, weekly ladder, Elo curves, matchmaking window, clock/adjourn | ladder page + /ratings |
| **P4** | Tournament v1 (ladder/arena cycle + join), standings, auto-pairing | one 8-player event run end-to-end |
| **P5** | Seamlessness: roster→lobby merge, server DM, cross-challenge (room player ↔ ladder player), chat transport picker | challenge a room player from the ladder list, no mode switching |
| **P6** | Fair play: time profiles, audits via sahku_ai, admin queue, verdicts, GDPR delete | flagged game replayed & voided in test |
| **P7** | Structured tournaments (RR/elim), PWA tournament tab, P2P commit-reveal dice (v2 dice), seed-chain publication | |

## 16. Security notes & risks

- **Server key custody:** seed in env file on the VM; rotation plan:
  `server_pubkey` pin + overlap-signing window (both keys valid 30 d).
  Key loss = games unverifiable → monthly off-VM backup of the seed
  (encrypted, offline copy).
- **Handle squatting / abuse:** rate-limit registration per IP (Postgres
  counters), profanity list, admin rename tool.
- **WS floods:** frame-size cap (64 KB — same headroom lesson as the iroh
  gossip 4096-byte incident: cap explicitly, test large snapshots), per-player
  msg/s budget, `gid` fan-out server-side.
- **JWT theft:** short TTL + rotating refresh + device signature required on
  every *game* frame, so a stolen token can observe but not move.
- **Clock skew:** server timestamps are authoritative in the chain; client
  clocks only cosmetic.
- **Replay across games:** canonical payload includes `gid`+`seq`+`nonce`;
  global `nonce` uniqueness enforced in DB.
- **Referee divergence JS↔Python:** the biggest silent risk. Mitigation:
  golden fixtures (P2 gate), a daily randomized parity fuzzer
  (`python -m ref.fuzz --js node --engine js/engine.js`), and the client's
  independent referee refusing server frames (symmetric distrust, as today
  with remote engines).
- **AGPL:** server repo is AGPL-3.0-or-later, same as the PWA; sahku_ai key
  stays out of repo (localStorage pattern preserved).
