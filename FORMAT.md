# The item format

**Draft.** No app reads or writes it yet, and it may still change.

One zip per item version, `items/<kind>/<id>/<version>.zip` in a hub:

    manifest.json   what it is
    item.json       the content
    portrait.png    or .jpg: a character's picture, or a sample drawn in a style (optional)

`manifest.json`:

```json
{"format": "jp_hub_item", "format_version": 1,
 "kind": "era", "id": "harbour-winter-3fa9c210", "version": 2,
 "name": "Harbour, the long winter", "about": "One or two sentences.",
 "by": "A name the author chose", "basis": "original", "licence": "CC BY 4.0", "rating": "teen",
 "published_at": "2027-01-10T12:00:00Z", "notes": "What changed in this version",
 "suggests": [{"kind": "setting", "id": "saltmarch-90be11d4", "name": "Saltmarch",
               "why": "How tide magic works is in the setting"}],
 "characters": [{"id": "ottoline-pike-77c0e2ab", "name": "Ottoline Pike", "in_cast": true}],
 "content": "content_hash of item.json"}
```

| Kind | `item.json` |
|---|---|
| `setting`, `era` | the `World` fields without ids of its own project: name, description, rules, narrator_guidance, lore, and for an era starts, ends, timeline. `access` holds hub ids. No `cast`: it is `characters` in the manifest. No `builds_on`: it is in `suggests` |
| `character` | `adventure.template_out` without `image`: a V3 card, with the character's own lore and secrets |
| `style` | npc_maker's template document (`portrait_templates.check`). A `fallback` that isn't a shipped preset is dropped |
| `pack` | `{"items": [{"kind", "id", "version", "ticked": true}]}` |

`content_hash` is the sha256, in hex, of the content written as JSON with sorted keys, no spaces and only ASCII.
`basis`: `original`, `fan work`, `licensed`. `licence` may be left out or empty. `rating`: `everyone`, `teen`, `mature`.

Limits, checked from the headers before anything is read: 8 files, 16 MiB a file, 32 MiB an item, a compression
ratio of 400 for files over 1 MiB, names only as above, no links. 200 items in a pack. `name` 80 characters,
`about` 600, `notes` 600, `why` 200. A newer `format_version` is refused by name.

`index.json` for an address: `{"format": "jp_hub_index", "format_version": 1, "name", "public": bool, "items":
[manifest + {"file", "size", "sha256"}]}`, newest version of each item first. Read again after 10 minutes; at most 8 MiB.

Items name each other by hub id. A `suggests` entry never blocks: someone who adds an era can take the
suggested setting, use one of their own, or have none, and can pick which of its characters come along.
