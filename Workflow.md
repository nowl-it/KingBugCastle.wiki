# Workflow — day-to-day development loop

For anyone editing `server/`. Read this before touching `server.py` or `data/*.json`.

---

## Where does my change go?

| You're changing... | Edit this |
|---|---|
| A response value with no per-request logic | `data/static_overrides.json` — add the route key, no code change |
| A constant used by a response with per-request logic | `data/response_config.json` |
| A template field for artifact/accessory/treasure/rift-weapon | `data/item_templates.json` |
| Player identity/currency/card-template/deck seed defaults | `data/default_player.json` |
| New route logic (state mutation, computed values) | The module that owns that subsystem in `server/routes/`. Only wiring and leftover handlers live in `server.py`. |
| A binary patch to the client `.so` | `rebuild_arm64.py` (v170) or `builders/build_private.py` (v171/v172). Offsets are per-version. |
| A client-side UI behaviour / il2cpp hook | `jni/stub.cpp` → cmake build → `cp libxigncode.so xigncode_stub/arm64/` |
| The build/patch/sign/install pipeline itself | `rebuild_arm64.py` (v170), `builders/build_private.py` (v171/v172) |

---

## The edit-test-deploy loop

### 1. Edit
Edit `server.py` and/or `data/*.json`.

### 2. Syntax-check
```bash
python3 -c "import ast; ast.parse(open('server.py').read()); print('ok')"
```

### 3. Restart the server
The TUI handles this automatically:
```bash
python server/run.py
```

If restarting manually, kill both uvicorn processes and relaunch. No `--reload` —
module-level globals (`DEFAULT_ARTIFACTS`, `RCFG`, `STATIC_OVERRIDES`) are built once
at import from `data/*.json`, so a stale process serves stale data.

### 4. Run regression checks
```bash
# Artifact invariant check
python3 server/tests/test_artifact.py

# All tests
for f in server/tests/test_*.py; do python3 "$f" >/dev/null 2>&1 || echo "FAIL $f"; done
```

### 5. Test on device
Clear logcat, relaunch, and tap through the screen you changed (the user does this
themselves — never use `adb input tap` for interactive flows):
```bash
adb -s <serial> logcat -c
adb -s <serial> shell am force-stop com.nowl.castle
sleep 1
adb -s <serial> shell am start -n com.nowl.castle/.MainActivity
```

### 6. Check for crashes
```bash
adb -s <serial> logcat -d | grep -iE "AndroidRuntime|Unity.*Exception|FATAL"
```
Empty output = no crash.

### 7. One crash at a time
Fix, restart, retest. Don't batch multiple unverified guesses into one test cycle.

---

## Sanity-check commands

```bash
# Module import + route/artifact count
python3 -c "import server; print('routes:', len(server.OVERRIDES)); print('artifacts:', len(server.DEFAULT_ARTIFACTS))"

# Artifact regression
python3 server/tests/test_artifact.py

# Response contract audit (351 routes, checks what client READS)
python3 server/api_audit.py

# Route coverage (every path has a handler)
python3 server/route_coverage.py

# Dashboard template check (catches compile errors)
node server/webui/check_templates.mjs

# NEO unpacker self-check
python3 server/patchers/unpack_neo.py --self-check

# Preflight for public exposure
python3 server/preflight.py
```

---

## Rules (violating these has caused real crashes)

- **Never guess a response shape.** Shape comes from `il2cpp/v170.0.03/dump.cs` (grep the `*ResponseModel` class). Value constraints from Ghidra decompilation of the consuming method.
- **AES padding is space-pad, not PKCS7.** `aes_encrypt()` in `server.py` does this. Don't change it.
- **Direct `@app.get/post` routes register BEFORE the dynamic loop.** First match wins.
- **`data/*.json` is read once at import.** Restart after editing — a running process won't pick up changes.
- **`state/players.db` is live per-request.** No restart. Edit from the dashboard, not by hand.
- **Restart BOTH uvicorn processes** after a master-data bundle change (`rebuild_xml_bundle.py`). Both cache `real_cdn/*` at import.
- **Never hand-edit `xml_live` for a change you want to survive a refresh.** Put it in `server/local_mods/`.
- **Zero XML comments in `Strings_*.xml`.** A single comment breaks the entire locale's runtime dictionary. `rebuild_xml_bundle.py` refuses to run if it detects one.
- **The user taps the device screen themselves.** Don't use `adb input tap`.

---

## Further reading

- [Architecture](Architecture) — the four data planes
- [Save Editing](SaveEditing) — grant items/currency
- [CDN Master Data](CDNMasterData) — edit XML and push to client
- [HANDOVER.md](https://github.com/nowl-it/KingBugCastle/blob/main/HANDOVER.md) — traps, environment knobs, recurring job
