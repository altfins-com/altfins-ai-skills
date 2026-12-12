# Example Workflows

Reviewed against CLI v1.3.0 on 12 December 2026.

This file provides example command patterns for `altfins-market-researcher`.

## Validation basis

These examples are grounded in:

- the official altFINS CLI documentation
- the real installed `af` help output
- the observed command metadata from `af commands -o json`

## Command family examples

### Ticker and market lookup

```bash
af refs symbols --asset-type crypto --search AMP -o json
af refs symbols --asset-type stocks --search AMP -o json
af refs symbols --asset-type forex -o json
```

Confirm the name, symbol and market before querying history. If the combined REST catalogue omits forex, CLI v1.3.0 fetches it separately. The CLI resolves `EUR/USD` against the forex catalogue. Use compact `EURUSD` only with `--asset-type forex`. An explicit `FX_EURUSD` skips the lookup. A dry run previews the expected ID without verifying it.

### Market scan

Use when the user wants a quick screener-style overview for a known set of symbols.

#### Simple flags version

```bash
af markets search --symbols BTC,ETH,SOL --interval DAILY --display-type MARKET_CAP,RSI14,MACD
```

#### Screener filter flags version

```bash
af markets search --coin-type REGULAR --support-resistance BROKEN_ABOVE_RESISTANCE --rsi-divergence BULLISH --display-type MARKET_CAP,RSI14,PRICE_CHANGE_1W
```

#### Body-planning version

```text
Use af markets search with --filter @market-screen.json or --stdin-json when the request needs object-array filters such as numericFilters, signalFilters, crossAnalyticFilters, candlestickPatternFilters, or analyticsComparisonsFilters. If the exact body keys are not validated for the current task, describe the JSON at the planning level and add a --dry-run preview step.
```

### Signal scan

Use when the user wants recent signal feed events filtered by direction and time.

#### Simple flags version

```bash
af signals list --asset-type stocks --symbols NVDA --direction BULLISH --size 5 --fields symbol,timestamp,eventKind,signalPrice,levels,lastPrice -o json
```

#### Body-planning version

```text
Use af signals list with --filter or --stdin-json when the request combines multiple signal constraints that are awkward to express as simple flags. Add --dry-run when handing the request to another agent.
```

### Analytics history lookup

Request several indicators on the same completed candles for one instrument.

#### Simple flags version

```bash
af analytics history --asset-type stocks --symbol NVDA --type RSI14,SMA50 --interval DAILY --size 50 -o json
```

This page costs one API credit for 50 candles and two indicators. Keep the `analytics[]` entries with each candle's UTC open time. Increase the page size to 100 for two credits.

### Cross-market snapshot and stock patterns

```bash
af ohlcv snapshot --asset-type stocks,forex --symbols NVDA,EUR/USD --interval DAILY -o json
af patterns list --asset-type stocks --symbol NVDA --pattern-type CHART_PATTERNS --stage BREAKOUT --direction BUY --size 5 -o json
```

Use history when a completed candle is required. A pattern direction describes the observed pattern and provides no authorization to place an order.

### OHLCV history export

Use when the user wants reusable candle data for downstream analysis.

#### Simple flags version

```bash
af ohlcv history --symbol BTC --interval DAILY --from 2026-03-01 --to 2026-03-18 -o json
```

#### Body-planning version

```text
Keep OHLCV history flag-first unless the task explicitly calls for a more unusual request shape. Prefer output-mode guidance over speculative body design.
```

### Technical analysis lookup

Use when the user wants curated technical analysis entries rather than raw history.

```bash
af ta list --symbol SOL
```

### News lookup

Use when the user wants recent news summaries in a date window.

#### Simple flags version

```bash
af news list --from 2026-03-01 --to 2026-03-18
```

REST summaries accept date bounds only. For source or symbol-keyword filters, check whether the connected MCP server exposes crypto news search.

## Safe wrapper patterns

### Dry-run wrapper

Use when the request body or endpoint mapping matters before execution.

```bash
af markets search --symbols BTC,ETH --display-type MARKET_CAP,RSI14 --dry-run -o json
```

### Export wrapper

Use when the workflow is meant for pipelines or handoff.

```bash
af signals list --direction BULLISH --from 2026-03-01 -o json
```

### Discovery wrapper

Use when the next agent needs validated command or endpoint discovery.

```bash
af commands -o json
```

## Usage rules

- Do not copy these examples blindly when the user intent points to a different command family.
- Re-check subcommand help if you are adding or changing flags.
- Prefer `--filter` or `--stdin-json` when the request shape becomes more complex than a few simple flags.
- If the exact body schema is not validated for the task, write a planning note instead of fake JSON.
