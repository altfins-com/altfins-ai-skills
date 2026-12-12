# Validated MCP Anchors

Documentation and native discovery reviewed on 12 December 2026.

Primary snapshot file:
- [documented-surface.json](https://github.com/altfins-com/altfins-ai-skills/blob/v1.2.0/docs/validated-surfaces/mcp/documented-surface.json)

## Official source

Primary reference: <https://altfins.com/crypto-market-and-analytical-data-api/documentation/mcp-server/>

## Confirmed MCP Facts

### Endpoint

The documented surface snapshot lists this MCP endpoint:

```text
https://mcp.altfins.com/mcp
```

### Transport

The documented surface snapshot records Streamable HTTP MCP transport.

### Authentication

The documented surface snapshot records the required API key header:

```text
X-Api-Key: YOUR_ALTFINS_API_KEY
```

### Documented capability families

The official docs currently describe these capability families:

- Screener
- Technical Analysis
- OHLCV Data
- Analytics History
- Signal Feed
- News
- Calendar Events
- Portfolio

These names are safe to use as high-level categories. They are not a substitute for real runtime tool discovery.

## Client Setup Anchors

The documented surface snapshot currently includes setup guidance for:

- Claude Desktop
- Claude Code
- VS Code (GitHub Copilot)
- Microsoft Copilot Studio

## Safe Usage Guidance

- Discover real tools from the MCP client before naming or calling them.
- Use the documented capability families to decide which research route fits the task.
- If the task requires a capability outside the documented families, call that out explicitly.
- Keep analysis grounded in returned MCP data, not in generic market assumptions.

## Observed tools

Eight of the 16 [observed tools](https://github.com/altfins-com/altfins-ai-skills/blob/v1.2.0/docs/validated-surfaces/mcp/tools-list.json) accept `assetType` as an array of uppercase strings. Use `["CRYPTO"]`, `["STOCKS"]` or `["FOREX"]` to resolve a shared ticker. Use the symbol returned by the connected catalogue.

| Tool | Inputs and scope |
| --- | --- |
| `symbols_getAvailableSymbols` | Search with `quickSearch` and a market. Verify the name and asset type. |
| `screener_getAltfinsScreenerData`, `screener_getAltfinsScreenerDataByPresetFilter` | For preset names, discover `screener_getPresetFilterTypes`. |
| `ohlc_getHistoryData`, `ohlc_getLatestData` | History requires `symbol`, `from` and `to`. Latest takes `symbols` and can include a forming candle. |
| `analytics_getHistoryData`, `analytics_getAllLatestHistoryData` | History takes an `analyticsType` array even for one ID. Latest takes a single string. Discover IDs with `analytics_getAnalyticsTypes`. |
| `signal_feed_data` | Provide `signals`. Keep saved observations separate from current quotes. |

Example history arguments for one completed stock candle with two indicators

```json
{"symbol":"NVDA","assetType":["STOCKS"],"timeInterval":"DAILY","analyticsType":["RSI14","SMA50"],"size":1}
```

In `analytics[]`, use `value` for formatted text and `rawValue` for calculations. Percentages are fractions. An entry with only `id` and `name` has no observation. A saved zero is valid. Read `SUPPORT_RESISTANCE` from `candleEnd`, `supports` and `resistances`.

Editorial technical analysis, news, calendar and portfolio cover crypto. Use `news_getCryptoNewsSources` and `news_getCryptoNewsMessages` for news source discovery and filters. Calendar accepts symbol CSV. Portfolio is an opt-in account read. This capture contained no chart-pattern or AI setup tool.

Direct clients use an API key. The hosted OAuth connectors for Claude and ChatGPT were described as in review on the observation date.
