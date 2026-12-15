# free-search for OpenAI Codex

[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/keyless%20engines-25-blue)](https://github.com/terry2010/free-search-core)
[![llms.txt](https://img.shields.io/badge/llms.txt-agent--readable-purple)](llms.txt)

**Zero-config web search for Codex.** 25 keyless engines with failure-aware fallback, cross-engine consensus ranking, page fetching, and live engine health probes. No API key. No account. Works with any model — including fully local ones. *(Unofficial community plugin, not affiliated with OpenAI.)*

## Install

### Codex plugin (recommended)

```bash
codex plugin marketplace add terry2010/codex-free-search
codex plugin add free-search@codex-free-search
```

Or in the Codex app: **Add plugin marketplace** → `terry2010/codex-free-search` → install **free-search**.

### MCP server (any MCP host)

Codex also accepts a plain MCP server entry — add to `~/.codex/config.toml` (or your host's MCP config):

```json
{
  "mcpServers": {
    "free-search": {
      "command": "npx",
      "args": ["-y", "@free-search/mcp@0.5.4"]
    }
  }
}
```

Requires Node.js — the MCP server runs via npx.

## Tools

| Tool | What it does |
|---|---|
| `free_search` | Web search across keyless engines. Default: failure-aware fallback chain. Pin one with `engine`, or `engine: "all"` for parallel fan-out — URLs confirmed by multiple independent engines rank higher. |
| `free_fetch` | Fetch any URL as clean markdown of the main content. |
| `free_search_test` | Live engine health report: per-engine latency, result counts, failure classes (quota exhausted, bot-walled, region-blocked). |

A bundled **consensus-search skill** teaches the agent when cross-engine consensus matters — and that engine agreement alone never verifies a claim — API signatures, version facts, anything where one wrong answer costs you an hour — and when it's the wrong tool, like breaking news where consensus structurally favors established pages.

## Why this exists

Codex's built-in `web_search` only works on the OpenAI Responses backend and bills per call — users on custom providers (local models, proxies, other APIs) get nothing. Free Search gives every Codex session a live multi-engine toolkit: 25 keyless engines, parallel fan-out with consensus ranking, page fetching, and a health probe that shows which engines are alive right now.

## What it's good at

- **Consensus verification** — answers "how many independent engines agree on this?", which no single-backend search can.
- **Failure transparency** — the probe shows the live battlefield instead of silent degradation.
- **Zero keys forever** — no signup, no credit card, no vendor relationship, nothing to rotate.
- **Small-model friendly** — short tool names, engine errors spelled out in plain language.

## Data routing — where your queries go

Only the **query text** you ask the agent to search (plus an optional language/market hint) leaves your machine — the same exposure as typing into any search box, minus cookies and tracking. No API keys are sent unless you configure them; there is no account and no telemetry of ours. `fetch` retrieves the URL you give it directly.

**Default fallback chain** — keyless engines, no signup, tried in order until one answers:

| Engine | Endpoint(s) |
|---|---|
| Bing | `bing.com/search` (public results page) |
| DuckDuckGo | `html.duckduckgo.com`, `lite.duckduckgo.com` |
| AnySearch | `api.anysearch.com` |
| Exa | `api.exa.ai`, `mcp.exa.ai` |
| Keenable | `api.keenable.ai` |
| Firecrawl | `api.firecrawl.dev` |
| Parallel | `api.parallel.ai`, `search.parallel.ai` |
| You.com | `api.you.com` free tier, `ydc-index.io` |
| Tavily | `api.tavily.com` |

**Opt-in SERP engines** (`serp` mode — public CN search pages): `baidu.com`, `so.com` (360), `sogou.com`, `wx.sogou.com` (WeChat articles), `so.toutiao.com`.

**Keyed engines** — skipped entirely unless you set their env key yourself: Zhihu (`developer.zhihu.com`), Baidu Qianfan (`qianfan.baidubce.com`), Doubao (`open.feedcoopapi.com`), Aliyun DashScope (`dashscope.aliyuncs.com`), Zhipu (`open.bigmodel.cn`), Bocha (`api.bochaai.com`), Metaso (`metaso.cn`).

**Special cases**: SearXNG runs only against an instance you configure (`searxngUrl`) or the bundled public-instance list (opnxng.com, priv.au, searx.be, searx.tiekoetter.com, search.inetol.net, paulgo.io); TinyFish (`api.search.tinyfish.ai`) is available as an extra opt-in engine.

**Your controls**: pin one engine per call (`engine` param), reorder or disable engines via `chain`/`disabledEngines` in `~/.free-search/config.json` (loaded at server start — restart the host to apply), repoint any endpoint through its `FS_*_URL` env var, or route through your own proxy. Each endpoint is a separate third-party service governed by its own privacy policy — queries sent to them carry the same exposure as any web request.

## Honest limitations

Keyless engines rate-limit aggressively. The fallback chain absorbs this, but under heavy load results can be sparse or slow. This plugin is a resilience layer, not a replacement for a paid search API if you need guaranteed volume. Consensus fan-out costs latency — use it for facts worth verifying, not for every lookup.

## Links

- Source & issues: https://github.com/terry2010/codex-free-search
- Engine core: https://github.com/terry2010/free-search-core
- MCP shells on npm: `@free-search/mcp` · `free-mcp-search` · `@websearch/mcp`
- Agent-readable docs: [llms.txt](llms.txt) · [llms-install.md](llms-install.md)

MIT licensed.
