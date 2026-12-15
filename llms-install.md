# Install guide — codex-free-search (for agents)

## Codex CLI

```bash
codex plugin marketplace add terry2010/codex-free-search
codex plugin add free-search@codex-free-search
```

Verify: `codex plugin list` shows `free-search`; in a session the tools
`free_search`, `free_fetch`, `free_search_test` become available.

## Codex app (desktop/IDE)

Settings → Plugins → Add plugin marketplace → `terry2010/codex-free-search`
→ install **free-search**.

## Any MCP host (manual config)

Add a stdio server entry — command `npx`, args `["-y", "@free-search/mcp@0.5.4"]`.
The bundled `plugins/free-search/mcp.json` is a ready-made entry (server name
`free-search`, with `FS_TOOL_*` env armor for bare tool names).

## Prerequisites

- Node.js (the MCP server runs through npx; first run downloads the package)
- No API key, no account, no configuration needed

## Troubleshooting

- Tools missing after install → restart the Codex session/app
- Sparse results → run `free_search_test` to see which engines are alive;
  the fallback chain already skips dead engines automatically
- Pin behavior → pass `engine` param to `free_search`; `engine:"all"` fans out
