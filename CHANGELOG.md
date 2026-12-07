# Changelog

## 0.1.0 (2026-12-06)

- First release: a forwarding client for the hosted com.jyotishintelligence/sealed-forecasts MCP server (v1.1.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `search_sealed_forecasts`, `get_advisory`, `list_open_calls`, `get_calibration_and_integrity`, `get_map`, `ask_the_record`, `neural_search`, `get_information_yield`, `get_warning_timeline`, `get_regrade_kit`, `get_luck_test`, `get_corpus_insights`, `get_governance` — the full captured surface, 13 of 13 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `sealedcalls error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
