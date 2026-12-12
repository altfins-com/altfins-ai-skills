# Validated sources

Reviewed on 12 December 2026.

| Source | What it establishes |
| --- | --- |
| [Public endpoint documentation](https://altfins.com/crypto-market-and-analytical-data-api/documentation/) | Request semantics, entitlement, setup generation cost and pending behavior. |
| [Public OpenAPI download](https://altfins.com/crypto-market-and-analytical-data-api/openApi.json) | The static download contains 16 public v2 paths and still lists POST for snapshots. Endpoint documentation and live requests confirm GET. |
| [CLI v1.3.0 reconciled contract](https://github.com/altfins-com/altfins-cli/blob/v1.3.0/openapi/altfins-openapi.json) | All 21 public v2 operations, market selection and response shapes. The snapshot records its provenance. |
| [CLI command tree](validated-surfaces/cli/commands.json) and [manifest](validated-surfaces/cli/manifest.json) | Exact flags, required inputs, endpoint mappings and mutation metadata. Use the installed binary to check availability. |
| [Official CLI guide](https://altfins.com/crypto-market-and-analytical-data-api/documentation/altfins-cli/) | Installation, authentication and TUI navigation. |
| [MCP documentation](https://altfins.com/crypto-market-and-analytical-data-api/documentation/mcp-server/) and [documentation extract](validated-surfaces/mcp/documented-surface.json) | API-key access for direct clients and OAuth for hosted connectors. The docs listed Claude and ChatGPT directory integrations as in review. |
| [Native MCP tools/list](validated-surfaces/mcp/tools-list.json) | Sixteen tool names and their input schemas observed on the capture date. Discover tools for the current account before use. |

## Observed behavior

- Catalogue rows provide `symbol`, `name`, `assetType` and `platforms`. Both `NVDA` and `CS_NVDA` resolved to `NVDA` in stocks. An unscoped `AMP` selected Ameriprise stock. Explicit `CRYPTO` selected the Amp token.
- The forex-only REST catalogue returned 25 instruments. Both unscoped and combined three-market lookups omitted forex. Raw `EUR/USD` returned empty snapshots, screener and signal pages, and HTTP 400 for history. `FX_EURUSD` worked. Recheck a missing pair with an explicit forex lookup and use the identifier accepted by that interface.
- The observed catalogues contained 122 screener fields, 141 signal keys and 178 analytics IDs, including 35 `CD_*` candlestick indicators. Choose IDs from the catalogue for the requested endpoint. REST history accepts one ID or a list of up to 20. The observed MCP history schema requires a list.
- Current signal rows supply `direction`. Older responses can carry `bullish`. Saved `eventDetails.signalPrice` and crossed levels can be absent. Keep detection time, retrieval-time quote and plan delay separate.
- Monthly quotas distinguish ordinary API credits and AI generation prompts. Generating a setup consumes a prompt even when the server reuses an existing report.
