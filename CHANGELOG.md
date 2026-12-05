# Changelog

All notable changes to this project are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- GitHub Actions: CI runs the tests on Node 18 to 24, and tagging `v*` publishes to npm (trusted publishing) and creates the GitHub release.

## [0.2.1] - 2026-12-05

### Added

- `CHANGELOG.md`, `SECURITY.md`, `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md`.
- Issue templates (bug report, feature request) and a pull request template.
- npm and releases links in the README.

No code changes: the plugin behaves exactly like 0.2.0.

## [0.2.0] - 2026-11-29

### Added

- Support for opencode v2 (`@opencode/cli`) through `setup` and `provider.transform`, alongside opencode v1 (`opencode-ai`).
- The API key is read from opencode's `auth.json`, where FreeLLMApi's **Connect → OpenCode** stores it.
- The URL and key can come from plugin options or the `FREELLMAPI_BASE_URL` and `FREELLMAPI_API_KEY` environment variables.
- Published to npm as [`opencode-freellmapi`](https://www.npmjs.com/package/opencode-freellmapi), with sponsor links.

### Changed

- Requests `/models?available=true`, handles `null` context sizes, caps output at the context window and sets `tool_call` from `supported_parameters`.
- Helpers moved to `lib.js`, because opencode v1 calls every exported function as a plugin.

### Fixed

- No models were added when the key lived only in `auth.json`.
- An empty model list no longer removes the models opencode already had.

## [0.1.0] - 2026-06-27

### Added

- First version: syncs the FreeLLMApi model catalog into opencode v1's model picker at startup.

[0.2.1]: https://github.com/racstan/opencode-freellmapi/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/racstan/opencode-freellmapi/releases/tag/v0.2.0
[0.1.0]: https://github.com/racstan/opencode-freellmapi/commit/68c5c08
