# Plans — bot-seed

Local planning only: everything here is gitignored except this README
(the public seed pushes examples, not working plans).

| Folder | Holds |
|---|---|
| `_active/` | The current plan (at most one carryover after wrap) |
| `_complete/` | Finished plans |
| `_archive/` | Superseded / frozen history (incl. the retired `dev-log-sego.yaml`) |

Wrap (`wrap` / `wrap-universal`): move done → `_complete/`, superseded →
`_archive/`, and update the table in any plan that lists neighbours.
Live consumers keep tracked `Plans/` — see jenni-bot / martian-bot.
