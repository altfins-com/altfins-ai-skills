# Filter and Body Guidance

This file provides conservative guidance for command families that may need more than simple flags.

## Markets Search

Validated surface:

- `--symbols`
- `--interval`
- `--display-type`
- `--coin-type`
- `--categories`
- `--trading-type` and `--exchange` take one value each
- `--asset-type` accepts crypto, stocks, forex or a comma-separated combination
- `--percent-down-from-ath`
- `--ath-before`
- `--ath-after`
- `--support-resistance`
- `--support-resistance-lookback`
- `--week-52`
- `--rsi-divergence`
- `--new-low`
- `--new-high`
- `--macd`
- `--macd-histogram`
- `--min-market-cap`
- `--filter`
- `--stdin-json`

Guidance:

- use flag-first when the symbol list and display fields are straightforward
- check screener fields with `af markets fields` when needed. This lookup costs 10 API credits. Verify `--display-type` IDs against the [CLI enum appendix](https://github.com/altfins-com/altfins-cli/blob/v1.3.0/README.md#enum-appendix). The catalogue lists `MACD_SIGNAL` and `MARKET_CAP_TVL_PERFORMANCE`, while display filters use `MACD_SIGNAL_LINE` and `MARKET_CAP_TVL_PERFORMANCE_90D`. Select the current quote with `--fields lastPrice`.
- stay flag-first for current simple screener filters such as support/resistance, 52-week high/low proximity, RSI divergence, new local highs/lows, MACD, exchange, trading type, category, coin type, ATH date bounds, and minimum market cap
- switch to `--filter` or `--stdin-json` when the request needs object-array filters such as `numericFilters`, `signalFilters`, `crossAnalyticFilters`, `candlestickPatternFilters`, or `analyticsComparisonsFilters`
- current simple body keys validated from OpenAPI are `coinTypeFilter`, `coinCategoryFilter`, `tradingTypeFilter`, `exchangeFilter`, `athDateBeforeFilter`, `athDateAfterFilter`, `percentDownFromAthFilter`, `supportResistanceFilter`, `supportResistanceLookBackIntervals`, `weekAnalytics52Filter`, `rsiDivergenceFilter`, `newLowInLastPeriodFilter`, `newHighInLastPeriodFilter`, `macdFilter`, `macdHistogramFilter`, and `minimumMarketCapValue`
- if a requested body key is not in the validated list, describe the body at the planning level instead of writing fake JSON

## Signals Feed

Validated surface:

- `--asset-type`
- `--direction`
- `--signals`
- `--symbols`
- `--from`
- `--to`
- `--filter`
- `--stdin-json`

Guidance:

- stay flag-first for simple symbol, direction, and time-window requests
- use body planning when the user wants a more layered signal screen
- prefer `--dry-run` when handing off a more complex request
- use exclusive signal time bounds. The UTC `timestamp` records detection and can precede the daily close. A 24-hour plan delay leaves this timestamp unchanged.
- read optional `eventDetails.kind` (`STANDARD` or `SUPPORT_RESISTANCE`), `signalPrice` and `levels[]` from the saved event. Preserve each level's side, decimal price and crossing order. An approach records one level. Keep `lastPrice`, `priceChange` and `marketCap` with the retrieval time. Never fill a missing saved quote with the current one.

## Analytics History

Validated surface:

- `--asset-type`
- `--symbol`
- `--type`
- `--interval`
- `--from`
- `--to`
- `--filter`
- `--stdin-json`

Guidance:

- Validate IDs with `af analytics types`. This lookup costs one API credit per started 100 IDs, or two credits for the observed 178. Use `--type RSI14,SMA50` for one instrument and up to 20 IDs. The catalogue also includes `CD_*` candlestick indicators and `IR_*` signal labels.
- Match `analytics[]` by `id`. Display `value` as provided. For calculations parse the exact decimal string `rawValue`, where percentages are fractions. A saved `"0"` is zero. An entry with only `id` and `name` has no observation.
- In CLI JSON a single metric also has legacy fields such as the top-level numeric `value`. For multiple metrics, use the nested array or select IDs as columns with `--fields symbol,assetType,time,RSI14,SMA50`.
- Preserve `candleEnd`, `supports` and `resistances` for `SUPPORT_RESISTANCE`, including null slots.
- A page costs `ceil(size × number of IDs / 100)` API credits. Both history endpoints allow up to 1,000 candles per page. Use inclusive bounds on completed candles' UTC open times and verify the earliest available bar against plan limits.

## OHLCV History

Validated surface:

- `--asset-type`
- `--symbol`
- `--interval`
- `--from`
- `--to`
- `--filter`
- `--stdin-json`

Guidance:

- keep this flag-first unless the user asks for a more unusual request shape
- use `-o json` or `-o csv` when the result is clearly meant for downstream use
- budget `ceil(size / 100)` credits per requested page even when fewer candles are returned

## Snapshots and patterns

Use explicit `--symbols` for GET snapshots. Empty or omitted symbols can request the whole market. The latest candle can still be forming. Outside trading hours a stock or forex snapshot can report the last completed candle with a timestamp at its last millisecond.

For `af patterns list`, use `--pattern-type` with `CHART_PATTERNS`, `FIBONACCI_PATTERNS`, `KEY_LEVELS`, `CONSECUTIVE_CANDLES` or `BIG_MOVEMENT`. Stages are `EMERGING`, `BREAKOUT`, `APPROACH` or `COMPLETED`. Pattern directions are `BUY` or `SELL`. Feed directions are `BULLISH` or `BEARISH`.

## News List

Validated surface:

- `--from`
- `--to`
- `--filter`
- `--stdin-json`

Guidance:

- use flag-first for date-window searches
- use the discovered MCP crypto-news tool for supported source or symbol-keyword filters

## Core safety rule

If field-level certainty is missing, write:

- the command family
- the reason a body shape is needed
- the preferred transport (`--filter` file or `--stdin-json`)
- an optional `--dry-run` preview step

Do not fill in speculative JSON keys just to make the example look complete.

REST screener bodies use scalar strings for `exchangeFilter` and `tradingTypeFilter`, and an integer from 1 to 5 for `supportResistanceLookBackIntervals`. Use `--asset-type` for the `assetType` query parameter. Preset bodies use `presetFilterType`, optional `timeInterval` and `displayType`. News lists accept `fromDate` and `toDate`. Calendar accepts `assetSymbols` as CSV. Its current schema omits `myData`.
