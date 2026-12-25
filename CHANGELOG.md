# Changelog

## 0.1.1 (2026-12-25)

- Release archives now carry `LICENSE`, `NOTICE`, `README.md` and `CHANGELOG.md`, as Apache-2.0 asks.

## 0.1.0 (2026-12-25)

- Printed with CLI Printing Press (main at c13333ac, after 4.36.2) from a hand-written OpenAPI description of the Freelancer.com endpoints that answer without a token.
- Hand-written commands: `fresh`, `find`, `project`, `bids`.
- Read-only transport: every API client refuses requests other than GET and HEAD.
- `sync` copies open projects, skills, categories and currencies by default.
- Release workflow: binaries for macOS, Linux and Windows with checksums.
