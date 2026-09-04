# Setup — run your own KGC private server

Clone the repo, run one setup script, and you have your own King God Castle
private server that a modded client connects to. Works on **Linux, macOS, and
Windows**, against **redroid, BlueStacks, LDPlayer, or a real Android phone**.

---

## 1. Prerequisites

| Tool | Linux | macOS | Windows |
|---|---|---|---|
| apktool, apksigner, zipalign, adb, JRE | `sudo apt install apktool apksigner zipalign adb default-jre` | `brew install apktool android-platform-tools openjdk` (+ SDK build-tools for zipalign/apksigner) | Android SDK **build-tools** (apksigner.bat, zipalign.exe) + **platform-tools** (adb) + apktool + a JRE, all on PATH |
| Python 3.9+ | preinstalled | preinstalled | python.org |
| Node.js 20+ and pnpm 11.3 | package manager or nodejs.org | `brew install node pnpm` | nodejs.org, then `npm install -g pnpm@11.3.0` |

`python setup.py` checks all tools and prints what's missing.

---

## 2. Supply the game files

The game APK is **not** in this repo (copyright + 1 GB). On Linux x86_64, the bundled
`kgc-cli` can download the correct **King God Castle v170.1.00, arm64** XAPK:

```bash
mkdir -p apk && ./kgc-cli download -v 170.1.00 -o apk/
```

On macOS or Windows, place a legally obtained, complete arm64 `.xapk` or `.zip` in
`apk/` — the bundled `kgc-cli` is Linux x86_64 only.

> **Why v170.1.00?** It is the last version that ships `libil2cpp.so` in the APK,
> so the clone-and-run path patches it directly and needs nothing else. Newer
> **v171 / v172** clients pack the code inside XIGNCODE NEO and need an extra
> unpack step (`server/patchers/unpack_neo.py`) — see [docs/private-build.md](https://github.com/nowl-it/KingBugCastle/blob/main/docs/private-build.md).

> **Why `kgc-cli`?** APKs from third-party sites often strip `libil2cpp.so`.
> If the build fails with `libil2cpp.so not found`, re-download with `kgc-cli`.

---

## 3. Setup

Create a Python virtual environment and install dependencies:

**Linux/macOS:**
```bash
python -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell:**
```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Then install and run setup:
```bash
python -m pip install -r server/requirements.txt
python setup.py              # checks tools, extracts XAPK, makes keys/cert
```

---

## 4. Start the server

Two listeners: HTTP :8080 and TLS :8443 (the client talks HTTPS; the SSL-bypass
patch accepts the self-signed cert).

```bash
python server/run.py
```

Use `python server/run.py --check` to validate dependencies without starting anything.
Press `d` in the TUI to connect and wire the configured adb device. The launcher uses OS-native
process groups and stores logs in the OS temp directory.

---

## 5. Build + install the client

### A. Local testing — device is adb-connected (recommended)

Connect adb to your device/emulator:

| Target | Connect | Typical serial |
|---|---|---|
| redroid (Linux/Docker) | `adb connect localhost:5556` | `localhost:5556` |
| BlueStacks | enable ADB in settings, `adb connect 127.0.0.1:5555` | `127.0.0.1:5555` |
| LDPlayer | `adb connect 127.0.0.1:5555` | `127.0.0.1:5555` |
| Real phone (USB) | enable USB debugging, plug in | `adb devices` shows it |

Build and install the side-by-side test app (`com.nowl.castle`, "King Bug Castle"):

**Linux/macOS:**
```bash
ADB_SERIAL=<serial> python server/rebuild_arm64_mod.py --host 127.0.0.1
```

**Windows PowerShell:**
```powershell
$env:ADB_SERIAL = "<serial>"
python server\rebuild_arm64_mod.py --host 127.0.0.1
```

Route the device's :443 to your server's :8443:
```bash
adb -s <serial> reverse tcp:443 tcp:8443
```

Launch "King Bug Castle". Watch it connect in the TUI (select `Game TLS` to see the live log).

> `adb reverse` is per-connection — re-run after replugging USB or restarting the emulator.

### B. Share to remote players (no adb)

Bake a **public** server address into the XAPK. See **[SHARE.md](https://github.com/nowl-it/KingBugCastle/blob/main/SHARE.md)** — it covers host constraints, Cloudflare Tunnel / public-IP options, and produces `KingBugCastle.xapk`.

---

## Troubleshooting

### `libil2cpp.so not found` in config APK

Third-party APKs may strip the IL2CPP binary. On Linux:
```bash
./kgc-cli download -v 170.1.00 -o apk/
rm -rf apk/xapk_extracted && python setup.py
```
On macOS/Windows: replace the XAPK in `apk/`, remove `apk/xapk_extracted`, run `python setup.py`.

### `externally-managed-environment` on pip install

Use a virtual environment (see step 3).

### Google Play Services missing on redroid

Expected — the server still handles all API requests. To add GApps, use `redroid/redroid:12.0.0-gms-latest`.

### `adb reverse` stops working after reboot

Re-run `adb -s <serial> reverse tcp:443 tcp:8443` after replugging USB or restarting the emulator.

---

## Path overrides (non-standard layouts)

Override via env if needed: `KGC_ROOT`, `KGC_XAPK` (extracted-splits dir), `KGC_WORK` (build scratch), `ADB_SERIAL`.

---

## Further reading

- [Architecture](Architecture) — the four data planes
- [Workflow](Workflow) — day-to-day edit/test/deploy loop
- [HANDOVER.md](https://github.com/nowl-it/KingBugCastle/blob/main/HANDOVER.md) — maintainer onboarding, traps, environment knobs
