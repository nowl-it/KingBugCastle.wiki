# CDN Master Data — edit XML, push to the client

Master data (stage spawns, unit/skin/treasure definitions, localized `Strings`, `MinVersion` gates) is
what the **client** reads. It is delivered as a Unity **AssetBundle** at `server/real_cdn/xml`, served
by the server at `/patch/<folder>/ANDROID/xml`. Editing the server's own JSON API does **not** change
this — the client reads the bundle directly. This is **data plane 3** (see [Architecture](Architecture)).

---

## Source of truth

- **Edit** `server/xml_live/*.xml` (~143 files: `Units`, `Skills`, `Skins`, `Stages`, `Treasures`,
  every `Strings_<locale>`, …). `server.py` also reads this dir (`XML_DIR`) for its JSON API, and it is
  what `rebuild_xml_bundle.py` packs into the bundle.
- **Do not** edit files under `xml_history/` — that's a pristine reference clone, not what anything reads.

---

## Workflow

```bash
# 1. edit server/xml_live/<File>.xml
python3 server/rebuild_xml_bundle.py     # rewrites real_cdn/xml + updates AssetHash.txt (new md5)

# 2. restart BOTH uvicorns — they cache real_cdn/ at import
#    (TUI handles this; or: kill + relaunch both)

# 3. clear the device's downloaded bundle cache before next launch
adb -s <serial> shell "rm -rf /sdcard/Android/data/com.nowl.castle/files/UnityCache"
adb -s <serial> shell am force-stop com.nowl.castle
```

The `xml` line in `AssetHash.txt` (format `<name>:<md5hex>_<sizeInt>`) changes on every rebuild. The
client's CDN check compares hashes and **re-downloads** the bundle when it differs. Confirm by watching
the TLS log for `CDN GET /patch/<folder>/ANDROID/xml -> HIT`.

---

## Verify the bundle contains your edit

```python
import UnityPy
env = UnityPy.load("server/real_cdn/xml")
for o in env.objects:
    if o.type.name == "TextAsset":
        d = o.read()
        if getattr(d, "m_Name", "") == "Stages":
            s = bytes(d.m_Script).decode("utf-8", "ignore") if not isinstance(d.m_Script, str) else d.m_Script
            print(s[s.find("ID='101'"): s.find("ID='101'") + 300])
```

---

## CRITICAL — no comments in Strings files

`Strings_VI.xml` / `Strings_EN_US.xml` (and other locales) must contain **zero XML comments**
(`<!-- -->`). The client's `Localizer.ParseTextAsset` mishandles comment nodes while iterating
`<String>` children — a single comment silently breaks the **entire locale's** runtime dictionary, so
every `Localize(key)` returns the raw key. This is not size-related.

`rebuild_xml_bundle.py` refuses to run if it finds a comment in a Strings file — do not bypass
that check. (`Skills`/`Units`/`Stages` use a more tolerant parser; comments there are fine.)

---

## Key-redirect trick (localize content the devs never localized)

`Skill`/`ActiveSkill` entries accept explicit `<Name>`/`<Desc>`/`<LongDesc>`/`<ShortDesc>` tags (and
`Unit` accepts `<SubName>`) that redirect the Localizer lookup to **any existing key**. Without the tag,
the game derives the key from the entry's own id (`"SkillName_" + id`). Use this to borrow already-
translated text, or add fresh keys to `Strings_*` for content that shipped with only dev annotations.

Example: `<Name>SkillName_10790</Name>` on a different skill borrows Ophelia's already-translated name.

---

## Persistent edits — `local_mods/`

Put any edit you want to survive a CDN refresh in `server/local_mods/` — these are the single source
of truth for custom master-data edits and are all idempotent. `refresh_master_data.py` and
`rebase_xml_live.py` both call into `local_mods/` after importing fresh data.

**Never hand-edit `xml_live` for a change you want to persist.** It is overwritten at the next patch.

---

## Reverting

Pristine `xml` bundle backup: `server/real_cdn/xml.bak` (restore from here, don't re-clone).
The `real_cdn/` clone is folder-agnostic — served by filename — so bumping `patchFolder` in
`data/response_config.json` needs no re-clone.

---

## Further reading

- [Architecture](Architecture) — the four data planes
- [Content Unlock](ContentUnlock) — version-gated content
- [Stages & Spawns](StagesAndSpawns) — build a test stage
- [Save Editing](SaveEditing) — grant items/currency
