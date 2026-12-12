# Target Catalog

Reviewed on 12 December 2026.

This file maps common user intents to validated altFINS-facing target families.

Reference snapshots:
- [commands.json](https://github.com/altfins-com/altfins-ai-skills/blob/v1.2.0/docs/validated-surfaces/cli/commands.json)
- [documented-surface.json](https://github.com/altfins-com/altfins-ai-skills/blob/v1.2.0/docs/validated-surfaces/mcp/documented-surface.json)

## Beginner-Facing Category Layer

Use one of these plain-English categories first:

| Beginner-facing category | What the user usually means |
| --- | --- |
| find instruments | screen a market or shortlist candidates |
| check signals | look for bullish or bearish trigger-style results |
| look up indicator history | pull historical values for RSI, MACD, or similar metrics |
| look up price candles | get OHLCV history or snapshots |
| browse technical analysis | review curated technical analysis entries |
| get news or context | search summaries or inspect context around a coin |
| open an interactive browser | use the TUI instead of a one-shot export |
| ask for a full market analysis | produce a documented-MCP-ready analysis prompt or an interface-neutral research brief |

## Agent-Facing Routing Layer

| Beginner-facing category | Best validated target family | Preferred output mode |
| --- | --- | --- |
| find instruments | market screening | CLI-ready or interface-neutral |
| check signals | signal feed query | CLI-ready |
| look up indicator history | analytics history | CLI-ready |
| look up price candles | OHLCV history or snapshot | CLI-ready |
| browse technical analysis | curated technical analysis | CLI-ready or TUI |
| get news or context | news search or summary lookup | CLI-ready or interface-neutral |
| open an interactive browser | TUI surfaces | CLI-ready |
| ask for a full market analysis | documented MCP capability families or an analysis-oriented brief | documented-MCP-ready or interface-neutral |

## CLI-Oriented Targets

| User intent | Validated CLI target | Endpoint family |
| --- | --- | --- |
| Screen instruments by filters or display fields | `af markets search` | `/api/v2/public/screener-data/search-requests` |
| Discover available screener field ids | `af markets fields` | `/api/v2/public/screener-data/value-types` |
| Pull historical indicator or metric data | `af analytics history` | `/api/v2/public/analytics/search-requests` |
| Discover analytics type ids | `af analytics types` | `/api/v2/public/analytics/types` |
| Pull historical candles | `af ohlcv history` | `/api/v2/public/ohlcv/history-requests` |
| Pull latest candle snapshots | `af ohlcv snapshot` | `/api/v2/public/ohlcv/snapshot-requests` |
| Query signal feed results | `af signals list` | `/api/v2/public/signals-feed/search-requests` |
| Discover signal keys | `af signals keys` | `/api/v2/public/signals-feed/signal-keys` |
| Browse curated technical analysis | `af ta list` | `/api/v2/public/technical-analysis/data` |
| Search news summaries | `af news list` | `/api/v2/public/news-summary/search-requests` |
| Fetch a specific news summary | `af news get` | `/api/v2/public/news-summary/find-summary` |
| Discover intervals | `af refs intervals` | `/api/v2/public/intervals` |
| Discover symbols | `af refs symbols` | `/api/v2/public/symbols` |
| Inspect all API permit balances | `af quota all` | `/api/v2/public/all-available-permits` |
| Inspect current API permit balance | `af quota current` | `/api/v2/public/available-permits` |
| Inspect monthly API permit balance | `af quota monthly` | `/api/v2/public/monthly-available-permits` |

Current `af markets search` direct flags cover simple REST screener filters for support/resistance, 52-week high/low proximity, RSI divergence, new local highs/lows, MACD, exchange, trading type, category, coin type, ATH date bounds, and minimum market cap. Use `--filter` or `--stdin-json` for object-array filters such as numeric, signal, cross-analytic, candlestick, and analytics-comparison filters.

## TUI-Oriented Targets

The validated CLI snapshot also exposes these TUI surfaces:

- `af tui markets`
- `af tui signals`
- `af tui ta`
- `af tui news`

Use TUI-oriented targets when the user wants interactive browsing rather than a one-shot export.

## MCP-Oriented Target Families

From the documented MCP surface snapshot, the safe high-level families are:

- Screener
- Technical Analysis
- OHLCV Data
- Analytics History
- Signal Feed
- News
- Calendar Events
- Portfolio

Treat these as validated capability families until a connected MCP client reveals the discovered runtime tool list.

## When to Stay Interface-Neutral

Stay interface-neutral if:

- the user goal is clear but the target interface is not
- required fields such as symbol, interval, or date range are missing
- the request would otherwise force you to invent flags, JSON keys, or runtime tool names

## Setup and discovery routes

| Requested evidence | CLI v1.3.0 or connected MCP capability |
| --- | --- |
| Instrument identity | `af refs symbols --asset-type stocks --search Apple` or discovered `symbols_getAvailableSymbols` with `assetType: ["STOCKS"]` |
| Provider screener strategy | `af markets preset --preset TYPE`. Discover names through `screener_getPresetFilterTypes` when present. |
| Curated crypto technical analysis | `af ta list --symbol BTC` |
| Previously generated setup and report | `af setups list`, then `af setups report --id ID` (one API credit) |
| New AI setup for crypto, stocks or forex | `af setups generate --asset-type stocks --symbol NVDA --dry-run`. Obtain authorization to consume one monthly AI prompt. Follow a pending result by report ID. |
| Chart patterns for crypto, stocks or forex | `af patterns list --asset-type stocks --symbol NVDA --stage BREAKOUT --direction BUY`. Coverage depends on the plan and interval. |

The native MCP catalogue on 12 December had no chart-pattern or AI setup tool. REST news accepts date bounds. The discovered MCP crypto news tool supports symbol keywords and source filters.

## Choosing the right observation

- For 1 to 20 historical indicators on one instrument use `af analytics history --asset-type stocks --symbol NVDA --type RSI14,SMA50 --interval DAILY`. The discovered MCP `analytics_getHistoryData` takes `analyticsType: ["RSI14","SMA50"]`. Its latest-value counterpart takes one ID as a string.
- For a completed bar, use OHLCV history with inclusive UTC bounds. For the latest candle use `af ohlcv snapshot` with explicit symbols. A snapshot can include an open candle or the last completed candle outside trading hours.
- For a signal-time price request, retain `timestamp`, `eventDetails.signalPrice` and any `eventDetails.levels`. Signal bounds are exclusive. If saved data is absent, mark it missing. The retrieval-time `lastPrice` answers a different question.
