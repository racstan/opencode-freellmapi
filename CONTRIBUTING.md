# Contributing

Thanks for helping out. Bug reports, fixes and small improvements are all welcome.

## Before you start

- For a bug, open an issue with the bug report template.
- For a bigger change, open an issue first so we can agree on the approach.

## Development

The plugin is a plain ES module with no dependencies and no build step. You need Node.js 18 or newer.

```sh
git clone https://github.com/racstan/opencode-freellmapi.git
cd opencode-freellmapi
npm test
```

Run a single test:

```sh
node --test --test-name-pattern="uses provided context_length" index.test.js
```

## Rules that are easy to break

- `index.js` must export only `default`. opencode v1 calls every exported function as a plugin, so helpers go in `lib.js`.
- The plugin must never throw or block opencode's startup. On any fetch, parse or auth failure, or an empty list, it leaves existing models untouched.
- If you change how the URL or key are looked up, update the table in `README.md` too.
- Keep both opencode v1 and v2 working. `CLAUDE.md` describes how to test against real opencode.

## Pull requests

- Keep each pull request to one change, with tests for new behaviour.
- Make sure `npm test` passes.
- Add a line under an `Unreleased` heading in `CHANGELOG.md`.

By contributing you agree that your work is released under the [MIT License](LICENSE) and that you follow the [Code of Conduct](CODE_OF_CONDUCT.md).
