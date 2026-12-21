# Desktop Apps

Use `agent-desktop` for desktop UI automation. Before first use, run `agent-desktop skills get desktop` and `agent-desktop skills get platform`; check `agent-desktop <cmd> --help` for flags. Retry only when `error.disposition.retry` is safe. The `agent-desktop` MCP exposes the same commands over stdio (`desktop_snapshot`, `desktop_click`, etc.) with JSON envelopes.
