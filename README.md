<p align="center"><img src="logo.png" width="160" alt="Stock Expert AI logo"></p>

# Stock Expert AI Research — remote MCP server

A free, read-only [Model Context Protocol](https://modelcontextprotocol.io) server for US stock research, run by [Stock Expert AI](https://www.stockexpertai.com). It gives your AI assistant MoonshotScore ratings (0-100), the five pillar scores, side-by-side comparisons, ranked screens and earnings dates for 20,000+ US-listed stocks. Every answer carries an as-of date and a source link.

- **Endpoint:** `https://www.stockexpertai.com/mcp/research`
- **Transport:** Streamable HTTP
- **Auth:** none. No account, no API key.
- **Official MCP Registry name:** `com.stockexpertai/research` ([`server.json`](server.json))
- **Price:** free

This repository holds documentation and config examples only. The service is hosted by Stock Expert AI; no source code is published here.

## Tools

All five tools are read-only and idempotent. Full schemas as served by `tools/list`: [`tools.json`](tools.json).

| Tool | What it does |
|---|---|
| `stockexpertai_get_stock_summary` | Research summary for one stock: MoonshotScore, band, five pillar scores, one-line read, bull and bear case, dates and page link |
| `stockexpertai_compare_stocks` | Compare 2-4 stocks side by side on MoonshotScore, band and the five pillar scores |
| `stockexpertai_screen_stocks` | Ranked list for a sector, industry, theme or strategy, with the exact filter it applied |
| `stockexpertai_get_earnings` | Next listed earnings date (with a confirmed flag) and the last reported quarter for one stock |
| `stockexpertai_search_ticker` | Resolve a company name or partial ticker to covered US ticker symbols |

The server also exposes the MoonshotScore methodology as a resource (`stockexpertai://methodology`).

## Install

### Claude Code

```bash
claude mcp add --transport http stockexpertai https://www.stockexpertai.com/mcp/research
```

### Claude Desktop / claude.ai

Settings → Connectors → Add custom connector, then paste `https://www.stockexpertai.com/mcp/research`.

### Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "stockexpertai": {
      "url": "https://www.stockexpertai.com/mcp/research"
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "stockexpertai": {
      "type": "http",
      "url": "https://www.stockexpertai.com/mcp/research"
    }
  }
}
```

### Any client that reads `.mcp.json`

See [`.mcp.json`](.mcp.json):

```json
{
  "mcpServers": {
    "stockexpertai": {
      "type": "http",
      "url": "https://www.stockexpertai.com/mcp/research"
    }
  }
}
```

## Example prompts

- "What is Nvidia's MoonshotScore and what drives it?"
- "Compare MSFT, GOOGL and AMZN on Stock Expert AI's pillars."
- "Show the top-ranked dividend stocks."
- "When does Micron report earnings next?"

## Disclaimer

MoonshotScore is an educational rating, not investment advice and not a buy or sell recommendation. Past performance does not guarantee future results.

## Links

- Website: https://www.stockexpertai.com
- Connector page: https://www.stockexpertai.com/mcp/research
- Methodology: https://github.com/anaksedat-sudo/moonshotscore-methodology
- Privacy: https://www.stockexpertai.com/privacy
- Contact: sedat@stockexpertai.com

## License

The documentation in this repository is licensed under [CC BY 4.0](LICENSE). The hosted service and its data belong to StockExpertAI LLC; no source code is published.

## Try it
- Postman public workspace (6 ready requests): https://www.postman.com/aistockexpert-6983578/stock-expert-ai-research-api
- Gemini CLI: `gemini extensions install https://github.com/anaksedat-sudo/stockexpertai-mcp`
- Grok Build Directory: https://grok-build.directory/plugins/stock-expert-ai-research

## Cline (VS Code)
Open Cline → MCP Servers → Remote Servers, or add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "stockexpertai-research": {
      "type": "streamableHttp",
      "url": "https://www.stockexpertai.com/mcp/research",
      "disabled": false
    }
  }
}
```

No API key. Try: "What is Microsoft's MoonshotScore and its weakest pillar?"
