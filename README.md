# OX box announcements

Every OX box reads **`notices.json`** when it starts and whenever someone comes back to the app.
Messages with `"active": true` show as a banner at the top of the main screens. Viewers can close a
banner once they've read it; it won't come back on that box.

## Turn a message on or off
Edit `notices.json` on GitHub (pencil icon) and change `"active"` to `true` or `false`, then **Commit changes**.
Boxes pick it up the next time OX box opens or comes back (GitHub can take up to ~5 minutes to update).

Keep old messages in the list with `"active": false` so you can reuse them later.

## Each message
| Field | Needed? | What it does |
|---|---|---|
| `id` | yes | A short unique name, e.g. `maint-dec-7`. Use a **new id** for a new message (a closed message stays closed for that id). |
| `active` | yes | `true` = showing, `false` = kept for later |
| `text` | yes | The message |
| `title` | no | Bold words at the start |
| `type` | no | `info` (blue), `warning` (yellow) or `urgent` (red) |
| `from` / `until` | no | Dates like `2026-12-06`: only show between these days (the `until` day included) |
| `boxes` | no | Only these boxes, e.g. `["OX-7F3K", "OX-92QA"]` (Box ID is in Settings on each box) |
| `devices` | no | Only these: `android`, `lg`, `samsung`, `web` |

If the file has a typo, boxes keep showing whatever they showed before — check commas and quotes.
Nothing private goes in this file: it's public.
