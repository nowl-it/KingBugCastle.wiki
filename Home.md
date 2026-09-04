<div align="center">
  <h1>King Bug Castle (KBC)</h1>
  <p><strong>Private Server & Reverse Engineering Toolkit for "King God Castle" (v170.1.00 – v172.0.01)</strong></p>
</div>

> **Disclaimer:** This is a fan-made, non-profit project for educational, interoperability, and research purposes only. Not affiliated with Awesomepiece.

---

## What this is

A from-scratch reimplementation of the King God Castle backend (`com.awesomepiece.castle`, Unity 2022 IL2CPP). The repo contains:

1. **Server** (`server/`) — FastAPI answering **351 REST endpoints** the client can call. Player state in **SQLite** (`server/state/players.db`), response rules in JSON (`server/data/`).
2. **Client build pipeline** (`server/builders/build_private.py`) — takes the store APK, unpacks the XIGNCODE NEO anti-cheat container, injects the game code, rebinds hostnames, re-signs, installs.
3. **Master data** (`server/xml_live/` → `server/real_cdn/xml`) — a cloned CDN content bundle we re-serve and edit.

It works end to end: v172.0.01 client boots to a full lobby, Guest login succeeds, zero HTTP 500s across a play session.

---

## Pick your path

| I want to... | Read this |
|---|---|
| **Clone and run** a private server | **[Setup](Setup)** |
| **Understand the architecture** (four data planes, backend structure) | **[Architecture](Architecture)** |
| **Day-to-day development** (edit, test, deploy loop) | **[Workflow](Workflow)** |
| **Grant items / currency / skins** to a player | **[Save Editing](SaveEditing)** |
| **Unlock version-gated content** (treasures, skins, units) | **[Content Unlock](ContentUnlock)** |
| **Edit master data** and push it to the client | **[CDN Master Data](CDNMasterData)** |
| **Build a test stage** / training dummy | **[Stages & Spawns](StagesAndSpawns)** |
| **Talk to the server** with curl / python | **[API & Crypto](APIAndCrypto)** |
| **Maintain or take over** the project | **[HANDOVER.md](https://github.com/nowl-it/KingBugCastle/blob/main/HANDOVER.md)** |

---

## Architecture in 30 seconds

```
                    XML patch bundles
Android Client ───────────────────────►  CDN (real_cdn/xml)
   │                                 ▲
   │ HTTPS (TLS bypassed)            │
   ▼                                 │
FastAPI Server (:8080 HTTP / :8443 TLS) ──► SQLite players.db
   ▲
   │ Seed handshake (XIGNCODE stub + il2cpp hooks)
   └── libxigncode.so (native hooks, in-process)
```

Four **data planes** — know which one a change lands in:

| Plane | Where | Change takes effect |
|---|---|---|
| **Player state** | `state/players.db` (SQLite) | Next request, no restart |
| **API response shape** | `server.py` + route modules + `data/*.json` | Server restart |
| **Client master data** | `server/xml_live/*.xml` → bundle | Rebuild bundle + restart + clear device cache |
| **Client code** | `libil2cpp.so` inside APK | Full rebuild + reinstall |

Most "I changed it but nothing happened" bugs are editing the wrong plane. See [Architecture](Architecture).

---

## Repo layout

| Path | Purpose |
|---|---|
| `server/` | Core FastAPI server + route modules + build scripts |
| `server/routes/` | Domain handlers (`rift.py`, `accessory.py`, `shop.py`, `pvp.py`, `clan.py`, …) |
| `server/data/` | Static JSON: response templates, config, item templates, default player |
| `server/state/players.db` | Player state (SQLite/WAL, one row per account, managed via `playerdb.py`) |
| `server/xml_live/` | Live master data XML. Edit here, then `rebuild_xml_bundle.py` to push to client |
| `server/real_cdn/` | Cloned CDN bundles served at `/patch/{path}` |
| `server/builders/` | Client build pipeline (`build_private.py` for v171/v172) |
| `server/patchers/` | APK binary patchers: host rebind, metadata, NEO unpacker |
| `server/webui/` | Admin dashboard (Vue 3, vendored, no build step) |
| `server/webui-next/` | Next.js portal (optional) |
| `server/tests/` | 36+ assert-based sanity checks, no framework |
| `server/pipeline/` | `dump.cs` → `generated/models.json` + `restapi.json` + routes |
| `server/jni/` | Native stub source (`stub.cpp`) — builds to `libxigncode.so` replacement |
| `server/local_mods/` | Master-data edits that survive CDN refreshes |
| `docs/` | Operator playbooks (save editing, content unlock, CDN, stages, API) |
| `il2cpp/` | Dumped metadata (`dump.cs`, `script.json`, `global-metadata.dat`) |
| `ghidra/` | Ghidra project files |
| `kgc-cli` | Binary tool for asset extraction and CDN mirroring (Linux x86_64) |
| `SETUP.md` | Cross-platform first-run guide |
| `HANDOVER.md` | Maintainer onboarding: traps, recurring job, environment knobs |
| `AGENTS.md` | ARM64 patch inventory, RVA map, il2cpp internals |

---

## Environment

| Requirement | Linux | macOS | Windows |
|---|---|---|---|
| Python 3.9+ | preinstalled | preinstalled | python.org |
| apktool, apksigner, zipalign, adb, JRE | `sudo apt install apktool apksigner zipalign adb default-jre` | `brew install apktool android-platform-tools openjdk` (+ SDK build-tools) | Android SDK build-tools + platform-tools + apktool + JRE on PATH |
| Node.js 20+ and pnpm 11.3 | package manager | `brew install node pnpm` | nodejs.org, then `npm install -g pnpm@11.3.0` |
| Device | redroid (Docker), BlueStacks, LDPlayer, or real phone | Same | Same |

**No Android NDK/SDK needed** — native `.so` pieces ship prebuilt.

---

## Contributing

If you find an unmapped route returning `500` or an empty object, capture real traffic with `mitmproxy`, find the matching model in `server/generated/models.json`, and add the handler in the appropriate `server/routes/*.py` module or in `server.py` directly.
