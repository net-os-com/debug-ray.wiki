# Net OS Ray

The long-form documentation for the [debug-ray](https://github.com/net-os-com/debug-ray)
desktop app. The README covers installing it and pointing an application at it;
everything below explains what you are looking at and why it behaves the way it
does.

## The views

- **[[Stream]]** — every `ray()` call as it arrives, with a detail panel.
- **[[Requests]]** — one row per finished HTTP request, with queries, timeline,
  route, events, cache and response.
- **[[Tinker]]** — run PHP inside a container, against a tenant of your choosing,
  with saved snippets and class-name completion.
- **[[Tools]]** — run artisan commands, tail the logs, and check the search
  indexes against the database.

**Cmd-F** focuses the search box belonging to whatever is on screen.

## Working with it

- **[[MCP server]]** — let a Claude Code session read payloads itself.
- **[[Protocol notes]]** — the endpoints `spatie/ray` expects, and the one that
  has to answer 404.

## Maintaining it

- **[[Releasing]]** — the workflow, signing, notarisation, and opening an
  unsigned build.
- **[[App name and icon]]** — where the name and the icon actually come from.
