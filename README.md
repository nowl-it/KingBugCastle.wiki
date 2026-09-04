<div align="center">
  <h1>King Bug Castle</h1>
  <p>Private server + reverse engineering toolkit for<br>
  <em>King God Castle</em> (v170.1.00 – v172.0.01)</p>
</div>

> **Disclaimer:** This is a fan-made, non-profit project for educational, interoperability, and research purposes only. Not affiliated with Awesomepiece.

---

## What is this repo?

From-scratch reimplementation of the full King God Castle backend (`com.awesomepiece.castle`, Unity 2022 IL2CPP).

| Piece | What it does |
|---|---|
| **Server** (`server/`) | FastAPI, port 8080 (HTTP) + 8443 (TLS self-signed). Answers **351 REST endpoints**. State lives in SQLite (`server/state/players.db`), response rules in `server/data/*.json`. |
| **Client build** (`server/builders/build_private.py` + `server/patchers/`) | Unpacks XIGNCODE NEO, injects patched `libil2cpp.so`, bakes host → 127.0.0.1, re-signs, installs to device. |
| **CDN bundle** (`server/xml_live/` → `server/real_cdn/xml`) | Master data (stage spawns, item/skin/treasure definitions, localized strings) repackaged as a Unity AssetBundle, served locally on HTTP :8080. |

---

## One-day quick start

| Step | Linux/macOS | Windows |
|---|---|---|
| **1. Repo** | `git clone https://github.com/nowl-it/KingBugCastle.git && cd KingBugCastle` | same |
| **2. APK** | `mkdir -p apk && ./kgc-cli download -v 170.1.00 -o apk/` | Place arm64 `.xapk` into `apk/` |
| **3. Python env** | `python -m venv .venv && source .venv/bin/activate` | `py -m venv .venv && .\.venv\Scripts\Activate.ps1` |
| **4. Node + pnpm** | Install Node.js 20+ and pnpm 11.3 | same |
| **5. Install + setup** | `python -m pip install -r server/requirements.txt && python setup.py` | same |
| **6. Server** | `python server/run.py` | same |
| **7. Client** | See [Setup](Setup) | same |

Full details → [Setup](Setup) | Troubleshooting → [Setup#Troubleshooting](Setup)

---

## The four data planes

Most "it didn't work" bugs are editing the wrong plane:

| Plane | Where | Takes effect |
|---|---|---|
| Player state | `server/state/players.db` | Immediate, no restart |
| API shape | `server.py` + `server/routes/*.py` + `data/*.json` | Server restart |
| Client master data | `server/xml_live/*.xml` → bundle | Rebuild bundle + clear device cache + restart |
| Client code | `libil2cpp.so` inside APK | Full rebuild + reinstall |

Full details → [Architecture](Architecture)

---

## Key files you'll touch

| File / dir | What it is |
|---|---|
| `server/data/default_player.json` | New-player seed: currencies, card template, decks |
| `server/data/response_config.json` | API constants: version gate, season dates, patch folder |
| `server/data/static_overrides.json` | Static response overrides |
| `server/data/item_templates.json` | Artifact / accessory / treasure template shapes |
| `server/routes/*.py` | Domain handlers (rift, accessory, shop, pvp, clan, …) |
| `server/server.py` | Core server, direct route wiring, global helpers |
| `server/xml_live/*.xml` | Live master data — the single source of truth for client data |
| `server/rebuild_xml_bundle.py` | Rebuilds CDN bundle after editing `xml_live/` |
| `server/local_mods/` | Persistent XML edits (survive CDN refreshes) |
| `server/patchers/` | APK binary patchers: host rebind, metadata swap, NEO unpacker |
| `server/builders/build_private.py` | Client build for v171/v172 |
| `server/rebuild_arm64.py` | Client build for v170 |
| `server/webui/` | Vue 3 admin dashboard (no build step needed) |
| `server/requirements.txt` | Python deps (includes root + UnityPy + cryptography) |
| `AGENTS.md` | ARM64 patch inventory, RVA map, il2cpp internals |
| `HANDOVER.md` | Maintainer onboarding, environment knobs, traps |

---

## Useful one-liners

```bash
# Syntax-check server
python3 -c "import ast; ast.parse(open('server.py').read()); print('ok')"

# Artifact regression check
python3 server/tests/test_artifact.py

# Response contract audit (checks what the client READS)
python3 server/api_audit.py

# Route coverage (every path has a handler)
python3 server/route_coverage.py

# Dashboard template check
node server/webui/check_templates.mjs

# NEO unpacker self-check
python3 server/patchers/unpack_neo.py --self-check
```

---

## Regression tests

Standard library only. Run the suite anytime — tests validate invariants, not API contracts:

```bash
for f in server/tests/test_*.py; do python3 "$f" || exit 1; done
```

Key tests:
- `test_artifact.py` — artifact invariant (1/2/3/4 hidden-slot count must match target count)
- `test_deploy_config.py` — launcher, OS-level process stops, cross-platform paths
- `test_sidebar.py` — dashboard route menu covers every active route
- `test_item_templates.py` — item template keys resolve
- `test_skins.py` — skin equip / random / favorite path

---

## ARM64 binary patches

14 active patches in `rebuild_arm64.py` / `builders/build_private.py` (see [AGENTS.md](https://github.com/nowl-it/KingBugCastle/blob/main/AGENTS.md) for full inventory). Patches are applied after `d8sig` — never touch the existing output. Each patch checks its target prologue before writing.

| Label | Effect |
|---|---|
| ssl ×3 | `ValidateCertificate` → `mov w0,#1; ret` (bypass cert pinning) |
| firebase | `GameManager.CheckFirebase()` → ret (skips Play Services init) |
| pvp-init | `PvPPanel.<Init>` → early return |
| pvp-reward | `PvPPanel.GetReceivableWinRewardCount()` → 0 |
| shop-growth / shop-season | early-return on shop initializations |
| year-event / card-event / season-event | content flags → false |
| babel-data / content-alert | null-return / early-return |
| accessory | `GameManager.IsAccessoryUnlocked()` → true |
| shop-init | `ShopItem.Init()` null+empty-list crash bypass |

---

## Environment knobs

| Variable | Default | Meaning |
|---|---|---|
| `KGC_HOST` / `--host` | `0.0.0.0` | Bind address |
| `KGC_PORT` / `--port` | `8080` | HTTP port |
| `KGC_TLS_PORT` | `8443` | TLS port |
| `KGC_NO_TLS` | unset | Start HTTP only |
| `KGC_DEBUG` | `1` | Legacy debug toggle |
| `KGC_QUIET` | unset | Suppress startup banner |
| `ADB_SERIAL` | auto-detect | Target device serial |
| `SHARE_HOST` | `127.0.0.1` | Host baked into client APK |
| `KGC_APPLY_LDR` | unset | Re-enable rejected `ldr→mov` klass patch |

See [HANDOVER.md](https://github.com/nowl-it/KingBugCastle/blob/main/HANDOVER.md) for the full list.

---

## Developer overview

- **Day-to-day loop** → [Workflow](Workflow)
- **Edit XML → push to client** → [CDN Master Data](CDNMasterData)
- **Grant items / currency** → [Save Editing](SaveEditing)
- **Unlock content** → [Content Unlock](ContentUnlock)
- **Build a test stage** → [Stages & Spawns](StagesAndSpawns)
- **Talk to the server with curl / python** → [API & Crypto](APIAndCrypto)

---

## Contributing

If you find an unmapped route returning `500` or an empty object, capture real traffic with `mitmproxy`, find the matching model in `server/generated/models.json`, and add the handler in the appropriate `server/routes/*.py` module or in `server.py` directly.
