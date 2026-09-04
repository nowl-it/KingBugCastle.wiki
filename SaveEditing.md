# Save Editing — grant currency, items, units, skins, treasures

All player-owned state lives in **SQLite** (`server/state/players.db`, one row per account,
managed through `playerdb.py`). The server reads it **per request** (`load_state()`), so edits
are **live** — no restart, no client re-download. This is **data plane 1** (see [Architecture](Architecture)).

---

## Easiest path — the Admin dashboard

`python3 server/dashboard.py` → http://localhost:8081/ → **Players** tab. Create / clone /
activate / delete saves, field editor, raw-JSON editor. **Heroes** tab for owned vs missing,
level/soul/potential edits, grant one or all. **Mail** tab for per-player or broadcast with
a searchable catalog reward picker. No restart needed.

---

## Where state lives

| File | Content |
|---|---|
| `server/state/players.db` | SQLite, WAL mode. One row per account. **Always go through `playerdb.py`** |
| `server/data/default_player.json` | Seed for new-player creation (currencies, card template, deck) |

Top-level JSON fields in each row: `gold`, `cash`, `paidCash`, `heart`, `level`, `exp`, `name`,
`cards` (dict by unitId), `decks`, `inventoryItems`, `treasures`, `equippedArtifacts`, `missions`,
`tokens`, `buildingPoint`, `posts`, ...

---

## Currency / level / name

Use the dashboard field editor, or directly in the JSON blob:

```json
{ "gold": 99999999, "cash": 999999, "heart": 100, "level": 200, "name": "Tester" }
```

Next `/player` or `/player/currencies` fetch reflects it immediately.

---

## Cards (heroes) & skins

`cards` is a **dict keyed by unitId** (string). Each card:

```json
"10000": { "unitId": 10000, "level": 30, "potentialTier": 1,
           "skins": [1000001, 1000002], "currentSkin": 1000001,
           "favoriteSkinIds": [], "randomSkinApply": false, "soul": 999 }
```

- **Own a skin** → add its id to `skins`. **Equip** → set `currentSkin`.
- Skin ids come from `Skins.xml`; a hero's skins are `<Skin>` entries whose resolved unit = the hero. Only entries with a `<Prefab>` are renderable/ownable. Filter to `MinVersion <= 170100` to avoid future-gated skins.
- **Unlock all skins for all heroes** — parse `Skins.xml`, group renderable released skin ids by unit, write each list into the matching card's `skins`.

> **Equip persistence:** `/card/equipSkin` request model is `{unit, skin}` (NOT `unitId/skinId`). `set-skin-favorite` / `set-random-skin-apply` use `CardSkinEtcRequestModel {unitId, skinId, flag}`.

---

## Treasures (Legacies)

`treasures` is a **list**. The server auto-grants every *released* treasure by default
(`DEFAULT_TREASURES`, built from `_all_treasure_ids()` which filters `MinVersion > gate`). To
grant a specific one that isn't auto-included, append an entry shaped like `make_treasure()`:

```python
{ "id": <next_seq_id>, "treasureId": 30040, "accountId": 1, "level": 30, "exp": 0,
  "overcome": 10, "unitId": 0, "state": 0, "coolTimeEndAt": "2000-01-01T00:00:00.000Z",
  "createdAt": "<now>", "updatedAt": "<now>", "usedThemeList": [],
  "isEarlyAccessModeTestTreasure": false }
```

If the treasure is version-gated, you also need to un-gate it in master data — see [Content Unlock](ContentUnlock).

---

## Mail rewards (safe way to grant almost anything)

The dashboard **Mail** tab or `POST /admin/sendmail` can attach a reward. Supported types:

| Type | Effect |
|---|---|
| Gold / Cash / Heart | currency |
| Item | `st.inventory` (id from `InventoryItems.xml`, including reward boxes) |
| Unit / Card | `st.cards` |
| UnitSoul | `st.cards[id].soul` |
| Treasure | appended to `st.treasures` (skipped if already owned) |
| Artifact / Accessory | **display-only** — gift as an Item reward box instead (direct grant can crash `ArtifactOptionUI`) |

`_grant_reward()` mutates state on claim. The client re-fetches `/player`, `/player/getInventory`,
`/card/all` so the grant appears — no client-side apply needed.

---

## Custom mail text without a CDN rebuild

Server prefixes title/text with `@raw:` (`_process_posts()` in `server.py`). The native
`PostListItem.Set` hook strips the prefix and writes the literal straight into the Text component
via `set_text`, bypassing the Localizer. Mail without the prefix localizes normally.

---

## Key gotchas

- **`RewardResponseData.type` must be a client type string** (`Gold`, `Cash`, `Heart`, `InventoryItem`, `Key`, `UnitSoul`, etc.) — NOT `"Item"`. Unmatched types render wrong icons and garbage counts.
- **`Key` is a ShopItem id**, not an inventory id. `<Reward Type="Key" ID="370">` means ShopItem 370, whose `<KeyItem>` names the inventory row (370 → **380**).
- **ArtifactOptionUI crash risk** for directly-granted Artifact/Treasure/Accessory — prefer the normal ownership path (release gate + default grant) over raw mail-granting.
- **`potentialTier` default is 0.** The old `default_player.json` seeded 1, which showed "Thức tỉnh 1" on every fresh hero.

---

## Further reading

- [Architecture](Architecture) — the four data planes
- [Content Unlock](ContentUnlock) — version-gated content
- [CDN Master Data](CDNMasterData) — edit XML and push to client
