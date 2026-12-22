# Changelog

All notable changes to this documentation and to the public interface of the Tokenomat MCP servers are recorded
here. The format is based on [Keep a Changelog](https://keepachangelog.com/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- Second opinion: Claude Opus 5.6 (`claude-opus-5-6`) and Claude Sonnet 5.6 (`claude-sonnet-5-6`), released
  21 December 2026, replace the 5.5 versions in the catalog; `consensus` now uses `claude-sonnet-5-6` by default, both as
  one of the three models and for the synthesis. Prices per token are the same as for 5.5.

## [1.0.0] — 2026-12-01

Initial public documentation of the three hosted Tokenomat MCP servers.

### Added

- `README.md`: overview of the three servers (`ai.tokenomat/account`, `ai.tokenomat/media`,
  `ai.tokenomat/second-opinion`), quick start for OAuth and API keys, tool summaries, authentication and billing
  summaries.
- `docs/tools.md`: every tool of every server with its parameters, following the live `tools/list` schemas.
- `docs/authentication.md`: OAuth 2.1 (dynamic client registration, PKCE S256, one protected resource per server),
  Bearer API keys, key scopes and spending limits.
- `docs/pricing.md`: how the prepaid balance, LLM calls and media generations are charged, top-up methods and live
  prices through `list_models`.
- `docs/troubleshooting.md`: HTTP and tool error codes, body size and rate limits, media and second-opinion specifics.
- `docs/listing-copy.md`: canonical catalog texts for the repository and for each server.
- `examples/`: client configs for Claude Code, Claude Desktop (`mcp-remote` bridge), Cursor, VS Code, Windsurf and
  Codex.

[Unreleased]: https://github.com/Tokenomat-ai/mcp/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/Tokenomat-ai/mcp/releases/tag/v1.0.0
