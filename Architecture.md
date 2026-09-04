# Architecture

The King God Castle private server emulates the full game backend. Understanding the
**four data planes** and the **backend structure** is the most important thing before
making any change.

---

## The four data planes

Most wasted time comes from editing the right value in the wrong plane:

| # | Plane | Lives in | Change takes effect | Symptom when wrong |
|---|---|---|---|---|
| 1 | **Player state** | `server/state/players.db` (SQLite, one row per account) | Next request. No restart. | — |
| 2 | **API response shape** | `server.py` + route modules in `server/routes/` + `data/*.json` | Server restart (`run.py` auto-reloads) | Client shows nothing / crashes on null |
| 3 | **Client master data** | `server/xml_live/*.xml` → `real_cdn/xml` bundle | Rebuild bundle + restart + clear device UnityCache | "I edited the XML and nothing happened" |
| 4 | **Client code** | `libil2cpp.so` inside the APK | Full rebuild + reinstall | Only place a behaviour can change |

**Classic confusion:** granting a player a treasure = plane 1. Making that treasure
*exist and be un-gated* for the client = plane 3. Making the client stop crashing when
it renders it = plane 4. Three different edits, three different loops.

**Subtler split:** `server/xml_live/*.xml` feeds **both** plane 2 (the JSON API reads
it directly) and plane 3 (the bundle is built from it). Editing it changes the API
immediately but does **not** reach the client until you run `rebuild_xml_bundle.py`.

---

## System components

### FastAPI server (`server.py` + route modules)

The core. Answers all 351 routes the client can call. Registered in two layers:

1. **Direct handlers** — `@app.get/post` decorators for endpoints that need custom logic.
   Must be registered **before** the dynamic loop (FastAPI matches first-registration-wins).
2. **Dynamic routes** — a catch-all loop maps every remaining path to a model builder
   from `generated/route_models.json`. Unknown paths return an empty-but-valid model.

Route handlers are split into modules under `server/routes/`:

| Module | Owns |
|---|---|
| `player_routes.py` | Profile, currencies, tutorial |
| `card_routes.py` | Heroes, skins, soul, upgrades |
| `inventory_routes.py` | Items, inventory management |
| `challenge_routes.py` | Stages, invasion, difficulty |
| `artifact_routes.py` | Artifacts, option tiers |
| `game_routes.py` | Battle start/complete, game loop |
| `missions_routes.py` | Daily/weekly missions, rewards |
| `attendance_routes.py` | Login streaks, check-in |
| `seasonal_events_routes.py` | Time-limited events |
| `rift.py` | Rift weapons and crystals |
| `accessory.py` | Accessories: upgrade, reroll, presets |
| `shop.py` | Gacha, shop purchases |
| `pvp.py` | PvP matching, seasons, info |
| `colosseum.py` | Colosseum ranking |
| `clan.py` | Clan system |
| `territory_routes.py` | Territory/building points |
| `decoration_routes.py` | Decoration system |
| `roster.py` | Ranking/leaderboard data |
| `inbox.py` | Post/mail system |
| `direct_routes.py` | Auth, health, misc direct routes |
| `admin_api.py` | Dashboard admin endpoints |

Each module owns its handlers and exposes `handlers()` (a path→callable dict) and
`register(app, server_module)`. Cross-module helpers (grants, item counts) live in
`rewards.py`. Crypto/CDN/rate-limit/security live in `crypto.py`/`cdn.py`/`security.py`
and are wired via `register(app, ...)` right after the FastAPI app is created.

### State storage (`server/state/players.db`)

Player state is **SQLite** (WAL mode, one row per account), managed through `playerdb.py`.
Each API request calls `load_state()` which reads the relevant row — edits apply on the
client's next fetch with **no restart**.

An in-process `write_lock` (flock, cross-process) prevents lost updates across the two
uvicorn processes (HTTP :8080 and TLS :8443). The `asyncio.Lock` is taken **first** —
flock blocks the thread, so a second request in the same process would otherwise freeze
the event loop.

### Response data (`server/data/*.json`)

Response rules live in JSON, not in Python literals:

| File | Content |
|---|---|
| `response_config.json` | Version gate, patch folder, season dates, constants |
| `static_overrides.json` | Literal response bodies by route (no per-request logic) |
| `item_templates.json` | Artifact / accessory / treasure / rift-weapon template shapes |
| `default_player.json` | New-player seed: currencies, card template, deck, etc. |
| `route_models_extra.json` | Manual route→model pins with `_method` proof |

Rule of thumb: if the value doesn't change based on `st`/`body`, it's data — put it in
`data/`, not in a Python literal.

### Local XML CDN (`server/xml_live/` → `server/real_cdn/xml`)

The game downloads an XML AssetBundle at boot containing all master data: stage spawns,
unit/skin/treasure definitions, localized strings, version gates. We mirror the official
CDN locally.

- **Edit** `server/xml_live/*.xml` (~143 files)
- **Build** with `python3 server/rebuild_xml_bundle.py` → writes to `real_cdn/xml` + updates `AssetHash.txt`
- **Restart** both uvicorn processes (they cache `real_cdn/*` at import)
- Client detects hash change and re-downloads the bundle

Persistent edits (surviving CDN refreshes) go in `server/local_mods/`.

### Client build pipeline

| Version | Script | Notes |
|---|---|---|
| v170.1.00 | `server/rebuild_arm64.py` | Patches `libil2cpp.so` directly in APK |
| v171/v172 | `server/builders/build_private.py` | Unpacks NEO packer, injects lib, NOPs loader, patches SSL + NRE stubs |

Both produce a signed APK installed via `adb install`. The side-by-side variant
(`rebuild_arm64_mod.py`) installs as `com.nowl.castle` alongside the real game.

### Native stub (`server/jni/stub.cpp`)

Replaces `libxigncode.so`. After registering no-op `ZCWAVE_*` JNI methods (so the
client boots past the anti-cheat), a worker thread dlopen's `libil2cpp.so` and installs
il2cpp method hooks. Two techniques:

- **methodPointer swap** — intercepts Unity engine messages (e.g. `BattleManager.Update`
  for the in-battle stat poller that feeds the Battle Tracker dashboard tab)
- **inline detour** (`install_inline_hook`) — intercepts direct C#→C# calls
  (e.g. `PostListItem.Set` for custom mail title/text without a CDN rebuild)

### Admin dashboard (`server/dashboard.py` + `server/webui/`)

Vue 3 dashboard on port 8081. Vendored at `webui/vendor/` — no npm, no build step.
Nine tabs: Overview, Players, Heroes, Items, Accessory, Mail, Battle Tracker, Server, Account.

Player state lives in the same SQLite DB the server reads, so dashboard edits apply on
the client's next fetch with no restart.

---

## Boot flow (what the client does)

```
POST /auth/shake-hand          handshake
POST /auth/checkPatchVersion   {version} -> ok
GET  /auth/getPatchFolder      -> {patchFolder:"<date>"}
POST /auth/xcdSeed             XIGNCODE3 seed exchange
POST /auth/register | /login   -> AuthResponseModel {accessToken, seed, serverTime, ...}
GET  /player                   -> PlayerDataResponseModel (full profile)
GET  /player/currencies, /card/all, /deck, /treasure, /shop, ... (~350 more)
```

Backend hosts the client expects:

| Host | Role |
|---|---|
| `axis-game.awesomepiece.com` | Main game REST API (the 351 routes) |
| `kgc-k8s-1.awesomepiece.com` | Game k8s cluster |
| `isekai-lobbyserver.awesomepiece.com` | Lobby / realtime (arena, colosseum) |
| `castle-infra-server-*.run.app` | Infra / patch |
| `kgc-cdn-1.awesomepiece.com` | Addressables CDN |

All are redirected to `127.0.0.1` via `adb reverse` + host rebaking in the APK.

---

## Key invariants

- **AES padding is space-pad, not PKCS7.** The client's Newtonsoft throws on non-whitespace trailing bytes.
- **Direct routes must register BEFORE the dynamic loop.** FastAPI matches first-registration-wins.
- **`data/*.json` is read once at import.** Restart the server after editing.
- **`state/players.db` is live per-request.** No restart needed for state edits.
- **Bundle cache is cached at import.** Restart both uvicorn processes after `rebuild_xml_bundle.py`.
- **`config.RCFG` is mutated in place, never rebound.** Every module holds its own reference.
- **`OVERRIDES` must be built last**, after every `handlers()` merge. There is an assert.

---

## Further reading

- [Workflow](Workflow) — day-to-day development loop
- [Setup](Setup) — first-run guide
- [HANDOVER.md](https://github.com/nowl-it/KingBugCastle/blob/main/HANDOVER.md) — traps, environment knobs, recurring job
- [AGENTS.md](https://github.com/nowl-it/KingBugCastle/blob/main/AGENTS.md) — ARM64 patch inventory, RVA map, il2cpp internals
