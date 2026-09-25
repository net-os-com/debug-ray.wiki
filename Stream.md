# Stream

Every payload `ray()` sends, newest at the bottom, with a detail panel for the
selected row.

## How ray concepts map to the UI

- **Sources** are `origin.hostname`, so the host and each container appear
  separately. The rail shows `meta.project_name`.
- **Types** are the eight kinds from the design, derived from the payload type.
  A `log` payload counts as `dump` when its value is a var-dump.
- **Labels and colours** (`ray()->label()`, `ray()->green()`) arrive as their own
  payloads reusing the request uuid. Ray attaches them to the entry rather than
  listing them, so they become the row's label pill and stripe colour.
- **Connected clients** in Settings are derived from who has posted recently;
  ray has no handshake.
- `ray()->clearAll()` clears the stream. Unknown payload types still show up,
  as raw JSON.

Repeated payloads that arrive back to back are folded into one row with a count,
so a loop that logs the same line fifty times costs one row instead of fifty.
The row keeps the oldest of the run, so selecting it does not shift under you as
more arrive.

## Pause buffers rather than drops

The canvas simply skips events while paused. Silently losing payloads in a debug
tool is worse than holding them, so incoming events queue up instead and the
Resume button shows how many are waiting.

## Handing a payload to Claude Code

The detail panel has two copy buttons. **Copy payload** puts the readable value
on the clipboard — ray ships a plain-text rendering in `meta[0].clipboard_data`.
**Copy as Claude prompt** wraps it into a prompt: for an exception that means the
throwable, the application frames, and the source lines around the failing one.

For the same thing without the clipboard, see the [[MCP server]].
