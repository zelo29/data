# data

Open data for BotBlock.org, consumed for the API worker & website.

## Schemas

Schemas are available for each `data` type in [`schema`](schema):

- [`feature`](schema/feature.json)
- [`legacy`](schema/legacy.json)
- [`library`](schema/library.json)
- [`list`](schema/list.json)

## OpenAPI

OpenAPI documentation is available at [`openapi.yml`](openapi.yml).

## DiscordPlace listing (fork note)

- DiscordPlace listing: no new request (checked 2026-12-20), it is already merged: https://github.com/botblock/data/pull/117 (2026-11-18), live at https://botblock.org/lists/discordplace.com
- Last upstream merge: 2026-11-22 (#118). Follow-ups #119 (tracking parameters) and #120 (all site languages) were closed by the maintainer: URLs stay clean, `language` is the primary language only.
- Do not reopen either change, and do not send the local `language` edit (38d3a0c) upstream.
- Live check (2026-12-20): the BotBlock page and https://botblock.org/lists both link to https://discordplace.com/bots with `rel="noopener"` only, the page is in BotBlock's sitemap, and https://discordplace.com/bots lists bots.

### Working in this fork

- Past requests and maintainer comments: `gh pr list --repo botblock/data --state all`.
- Branch upstream requests from `upstream/master`, not `origin/master` (it keeps the refused edit and these notes).
- Run `npm test` on an ordinary clone: in a worktree `.git` is a file and `files.test.js` fails. No new root file (same test).
