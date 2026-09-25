# MCP server

`mcp/server.mjs` lets a Claude Code session pull payloads itself, so you can ask
about the last exception without leaving the conversation.

The Settings view carries the exact command for your checkout, a copy button,
and whether a session is currently attached:

```bash
claude mcp add netos-ray -- node /absolute/path/to/NetOS-ray/mcp/server.mjs
```

Tools: `list_ray_events` (newest first, optional type filter),
`get_last_exception` (trace plus the code around the failing line),
`get_ray_event` (one payload by id).

## It is not part of the app

Claude Code spawns the server, not the receiver — it is a separate Node process
that talks to the app over HTTP. That has two consequences.

The path you register points at a checkout on your disk, so registering it once
keeps working no matter which build of the app is running, packaged or not. The
packaged app does not ship `mcp/server.mjs`, which is why Settings can only show
the relative command there; with no checkout at all there is nothing to register.

And nothing about a stdio MCP server is observable from the app, so the server
posts a heartbeat to the receiver every 10 seconds and "connected" means one
arrived in the last 30. Expect the status to lag a session ending by up to half
a minute.

## The read endpoints are local-only

It reads from `http://127.0.0.1:23517/api/…`, served by the receiver itself.
Those read endpoints answer **only to this machine** — the receiver binds
`0.0.0.0` so containers can reach it, and without that check everything your app
dumps would be readable from the network. Docker Desktop proxies container
traffic through the host, so a container still counts as local; another machine
gets a 403.
