# Changelog

## 0.1.2 (2026-12-25)

- Reprinted with a research file, so `fresh`, `find`, `project` and `bids` are recorded as the CLI's own commands and wired the way the press expects, one file each.
- Removed a `jobs` command and `--wait` flags that did nothing: the generator had read Freelancer's `request_id` as an async job id.
- `projects list-reviews` and `users get-reputations` now show a working example; `users get-reputations` requires `--users`.
- The press's live gate passes: 146 of 146 tests against the live API.
- Proposed to the Printing Press library.

## 0.1.1 (2026-12-25)

- Release archives now carry `LICENSE`, `NOTICE`, `README.md` and `CHANGELOG.md`, as Apache-2.0 asks.

## 0.1.0 (2026-12-25)

- Printed with CLI Printing Press (main at c13333ac, after 4.36.2) from a hand-written OpenAPI description of the Freelancer.com endpoints that answer without a token.
- Hand-written commands: `fresh`, `find`, `project`, `bids`.
- Read-only transport: every API client refuses requests other than GET and HEAD.
- `sync` copies open projects, skills, categories and currencies by default.
- Release workflow: binaries for macOS, Linux and Windows with checksums.
