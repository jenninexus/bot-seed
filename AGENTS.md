# Bot Seed — agent map

Public Discord **Gateway** starter. Vendor-neutral. Do not copy live brand
apps into this tree.

## Start / wrap (every bot repo)

- **Start** (`start`, `start-universal`): read this file **first**, then
  `Plans/_active/`, then `docs/ROADMAP.md` if present. Never write a dev-log;
  the old `dev-log-sego.yaml` is frozen history in `Plans/_archive/`.
- **Wrap** (`wrap`, `wrap-universal`): move finished plans
  `_active/` → `_complete/`, superseded ones → `_archive/`, update
  `Plans/README.md` + ROADMAP, and leave at most one carryover in `_active/`.
- Plans layout (all bot repos): `Plans/_active/` · `Plans/_complete/` ·
  `Plans/_archive/` · `Plans/README.md`. Here `Plans/` is gitignored except
  `README.md` (local plans stay local in the public seed).

## Agent-command setup (`.claude/commands` → other agents)

This seed ships **examples only** — only `.example` files are pushed:

```bash
cp .claude/commands/discord-ops.md.example .claude/commands/discord-ops.md
# edit it: your commands, intents, deploy host. It is gitignored.
```

## Discord ops — SSOT pointers (don't copy runbooks)

| Need | SSOT (read there, don't duplicate here) |
|---|---|
| Gateway bot runtime/ops (live bots) | `jenni-bot/docs/GUIDE.md` · `martian-bot/docs/GUIDE.md` (this seed's example above is the starter shape) |
| Discord tools/services (history export, analysis, credential profiles) | sys-admin `docs/DISCORD-SERVICES.md` + `scripts/discord/` (`export-channel.cjs`, `build-chat-history.cjs`) — bot repos supply only their token/permissions |

Rule: this seed's example stays thin; anything brand- or network-specific
belongs in the live bot's GUIDE or the sys-admin SSOT, and this file links out.

- Claude Code reads `.claude/commands/<name>.md` directly.
- Codex / Cursor / Grok / OpenCode adapters (`.codex/skills/`,
  `.agents/skills/`, `.opencode/commands/`) are **generated** from
  `.claude/commands/*.md` by the studio sync tooling (`sync-all.ps1 -Project
  <checkout>`, see `docs/GETTING-STARTED.md`) — never hand-edit them, and
  they are gitignored here. A checkout that needs its own sync entry point
  adds `scripts/sync-all.ps1`; the global sync prefers it when present.
- Only `*.md.example` command files are tracked in this public repo.

## What this repo owns

- Greeter copy contract (`content/greeting.md`)
- Asset registry shape (`resources/assets.json`)
- Optional loft face catalogue (`resources/agency-profiles.json`)
- Embed anatomy (`docs/STYLE-SPEC.md` + `profiles/discord-bot.example.json`)
- Runtime: `src/lib/greeter.ts` + wave aggregate in `src/index.ts` + `/help` `/about` `/socials` + optional loft
- Gateway runbook: [`.claude/commands/discord-ops.md.example`](.claude/commands/discord-ops.md.example) (copy to `discord-ops.md`, gitignored)

## What this repo does not own

| Need | Go here |
|------|---------|
| Draft Patreon / Discord / X / site sisters | Socials (private today; public starter later) |
| Character lore / audit personas | [agency](https://github.com/jenninexus/agency) |
| Which *writing* register | [voice-seed](https://github.com/jenninexus/voice-seed) (public) |
| Dashboard `--dash-*` tokens | [theme-designer](https://github.com/jenninexus/theme-designer) |
| Live production apps | stay private — never clone those as the product |
| Secrets / SSH / MCP hub | not a product dependency |

## Registers (voice-seed)

| Register | Edit |
|----------|------|
| `botGreeter` | `content/greeting.md` |
| `discordVisual` | `docs/STYLE-SPEC.md` + `assets.json` colors |
| `agencyDiscordChat` | `resources/agency-profiles.json` `chatVoice` |

Do not dump résumé voice or Patreon “Hey friends” into the greeter.

## Hard rules

1. Example files stay fictional. No channel snowflakes, webhook URLs, or live site CDN.
2. Copy-don’t-import theme hex. Bots do not load CSS.
3. APP emojis only render when **this bot** posts. Webhooks cannot use them.
4. Image bytes live on **the user’s site HTTPS**, not `/opt/bot-seed/`.
5. Network admin tooling is not a clone requirement.
6. Default embed bar is Discord blurple. Example desks are Ink and Hue only.
7. README tip footer stays Patreon + PayPal + `github.com/jenninexus` — never the live studio website host (leakcheck).

## Related hub

Packaging, store board, and GitHub-visibility sequence are **not** this repo.
On studio machines they live in the local **product-design** hub (`/products` ·
`docs/PRODUCTS.md` · `docs/SEED-FAMILY.md` · `docs/BOT-SEED.md`). Live store until a
mini-devlog: the maker’s `/products#seed-family` band. Do not copy that sequence plan here.
`jenninexus/bot-seed` is the public seed. Re-run `npm run leakcheck` before every push.
Do not copy live brand apps into this tree.
