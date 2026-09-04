# Content Unlock — version gating (`MinVersion`)

The devs ship data **ahead** of release, then gate it by version. A treasure, skin, unit, or stage
can already be fully authored (buff logic, art, localized text) yet invisible in-game because its
`<MinVersion>` is higher than the running client. Because you control the private server's version
gate, you can flip these on early.

---

## The integer version

The client's version is an **integer**, not the dotted string: v170.1.00 → **`170100`**, v171.0.00 →
`171000`. Master-data `<MinVersion>N</MinVersion>` means "released at client version ≥ N".

---

## Two gates to lower

1. **Server-side grant filter** — `server.py` and `data/response_config.json` have version-gated
   thresholds (e.g. `_all_treasure_ids()`, content-gate checks). These decide what the server
   hands out / treats as released. Grep `170100` to find them; bump when the client version bumps.

2. **Client-side master data** — the `<MinVersion>` tag inside the entry in `server/xml_live/*.xml`.
   Even if the server grants ownership, the client may hide or mis-render an entry whose local
   `MinVersion` is in the future.

---

## Recipe — un-gate one entry

Example: treasure `30040` "Shadowless / Vô Ảnh" (a v171 Legacy) on a v170.1.00 client:

```xml
<!-- server/xml_live/Treasures.xml -->
<Treasure ID="30040">
  ...
  <MinVersion>171000</MinVersion>   <!-- change to 170100 -->
</Treasure>
```

Then:
1. Lower `MinVersion` → `170100` (passes both the server filter and the client's gate).
2. Grant ownership if needed — treasures are auto-granted once released; others per [Save Editing](SaveEditing).
3. Rebuild + push the bundle so the client sees it released:
   ```bash
   python3 server/rebuild_xml_bundle.py     # rebuilds real_cdn/xml + updates AssetHash.txt
   # restart BOTH uvicorns (see Architecture)
   adb -s <serial> shell "rm -rf /sdcard/Android/data/com.nowl.castle/files/UnityCache"
   adb -s <serial> shell am force-stop com.nowl.castle
   ```

---

## Caveats

- **Only un-gate what the client can actually render.** Future content whose art assets aren't in the current client bundle will show broken or crash — leave those gated until the client updates.
- **`ArtifactOptionUI` crash risk** for directly-granted Artifact/Treasure/Accessory — prefer the normal ownership path (release gate + default grant) over mail-granting them raw.
- When you **bump the whole client to a new version**, update the `170100` thresholds in `server.py`, `data/response_config.json`, and re-derive ARM64 patch offsets — see [AGENTS.md](https://github.com/nowl-it/KingBugCastle/blob/main/AGENTS.md).

---

## Further reading

- [Save Editing](SaveEditing) — grant items/currency
- [CDN Master Data](CDNMasterData) — edit XML and push to client
- [Stages & Spawns](StagesAndSpawns) — build a test stage
