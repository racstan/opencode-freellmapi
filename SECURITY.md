# Security policy

## Supported versions

Only the latest release gets security fixes.

| Version | Supported |
| ------- | --------- |
| 0.2.x   | Yes       |
| < 0.2   | No        |

## Reporting a vulnerability

Please **do not** open a public issue for a security problem.

Report it privately through GitHub: open the [Security tab](https://github.com/racstan/opencode-freellmapi/security) and choose **Report a vulnerability**. Include what you found, how to reproduce it, and which versions of the plugin and opencode you used.

You should get a first reply within a week. Once a fix is released, the advisory is published and you are credited unless you ask not to be.

## Scope

This plugin reads your FreeLLMApi URL and API key and sends the key only to that URL. In scope are, for example, the key being sent anywhere else, written to logs, or exposed to other plugins. Vulnerabilities in FreeLLMApi or in opencode themselves belong to those projects: [FreeLLMApi](https://github.com/tashfeenahmed/freellmapi) and [opencode](https://github.com/sst/opencode).
