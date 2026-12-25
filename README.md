# Freelancer.com CLI

A read-only command-line tool for [Freelancer.com](https://www.freelancer.com): find fresh postings in one call, read a posting in full, and see how its bids arrived. It uses the public REST API and needs no account, no sign-in and no token.

Made with [CLI Printing Press](https://github.com/mvanhorn/cli-printing-press) from a hand-written OpenAPI description of the endpoints that answer without a token (`spec.json`).

## What it does

| Command | What you get |
|---|---|
| `fresh` | Postings from the last N minutes that pass a rule you give: type, budget, a share of the average bid, payment verified, who may bid. One call. `--follow` keeps polling and prints each new match once. |
| `find` | The same search and filters without a time window: query, skills, language, fixed or hourly, budget range, newest first. |
| `project <id>` | One posting in full: description, budget, bid count and average, employer country, reviews and payment verification, and whether only Preferred Freelancers may bid. |
| `bids <id>` | Every bid on a posting: amount, minutes after the posting, share of the average, the bidder's review count and rating, plus a summary. |
| `sync`, then `search --data-source local` | A local SQLite copy of the open projects and skills, with full-text search offline. |
| `projects …`, `users …`, `contests`, `common …` | The raw API endpoints, one command each. |

Every command prints JSON when piped or with `--json`. `--select` picks fields, `--compact` shortens, `--dry-run` shows the request without sending it.

## It only reads

- The tool has no command that bids, messages, posts a project or changes an account.
- Every API client it builds, for the CLI and for the MCP server, is wrapped in a transport that refuses any request that is not `GET` or `HEAD` before a connection is opened (`internal/cli/readonly.go`, tested in `internal/cli/readonly_test.go`).
- It does not sign in, and it stores no Freelancer credential.
- Two optional features from the generator can send your own output to a place you name yourself: `--deliver webhook:<url>` and `feedback` with an endpoint you configure. Neither talks to Freelancer, and neither is on by default.

## Terms

This is an unofficial tool. It is not affiliated with or endorsed by Freelancer. Your use of Freelancer's API and data is governed by [Freelancer's terms](https://www.freelancer.com/about/terms) and the [API terms](https://developers.freelancer.com). Keep within the rate limit the API reports (200 calls a minute and 1,000 an hour, by its response headers on the day this was written); the client paces itself from those headers.

## Install

Download the archive for your system from the [latest release](https://github.com/fellowship-dev/freelancer-pp-cli/releases/latest), check it against `checksums.txt`, and put the two binaries on your `PATH`:

```bash
tar -xzf freelancer-pp-cli_0.1.0_darwin_arm64.tar.gz
shasum -a 256 freelancer-pp-cli_0.1.0_darwin_arm64.tar.gz   # compare with checksums.txt
./freelancer-pp-cli --version
./freelancer-pp-cli doctor
```

Archives exist for macOS (arm64, amd64), Linux (amd64, arm64) and Windows (amd64, arm64). Each holds `freelancer-pp-cli` and `freelancer-pp-mcp`, an MCP server with the same read-only commands as tools.

Or build from source with [Go 1.26.12 or newer](https://go.dev/dl/):

```bash
git clone https://github.com/fellowship-dev/freelancer-pp-cli.git
cd freelancer-pp-cli
make build            # writes bin/freelancer-pp-cli
make build-mcp        # writes bin/freelancer-pp-mcp
make test
```

## Examples

The output below is real, shortened to the first rows; bidder names and ids are blanked.

### Postings from the last hour

```bash
freelancer-pp-cli fresh --minutes 60 --json
```

```json
{
  "generated_at": "2026-12-25T22:16:53Z",
  "window_minutes": 60,
  "fetched": 14,
  "matched": 14,
  "projects": [
    {
      "id": 40883592,
      "title": "Assess Load-Bearing Bathroom Walls",
      "url": "https://www.freelancer.com/projects/architecture/Assess-Load-Bearing-Bathroom-Walls",
      "age_minutes": 2,
      "posted_at": "2026-12-25T22:14:37Z",
      "type": "fixed",
      "currency": "USD",
      "budget_min": 1500,
      "budget_max": 3000,
      "budget_max_usd": 3000,
      "bid_count": 19,
      "bid_avg": 1808.68,
      "bid_avg_usd": 1808.68,
      "payment_verified": false,
      "employer_country": "United States",
      "employer_reviews": 0,
      "employer_rating": 0,
      "preferred_freelancers_only": false,
      "sealed": false,
      "nda": false,
      "qualification_required": false,
      "language": "en",
      "skills": [
        "Building Architecture",
        "Structural Engineering",
        "Architecture"
      ]
    }
  ]
}
```

### A pass rule

Posted under 25 minutes ago, fixed price, budget up to 750 USD, 0.65 of the average bid between 60 and 250 USD, payment verified, bid count ignored:

```bash
freelancer-pp-cli fresh --minutes 25 --type fixed --max-budget-usd 750 \
  --avg-share 0.65 --share-min-usd 60 --share-max-usd 250 --payment-verified --json
```

Only passing postings come back, each with `share_of_avg_usd`. Add `--explain` to get every posting in the window with `pass` and the checks it failed:

```json
{
  "generated_at": "2026-12-25T22:16:54Z",
  "window_minutes": 25,
  "rule": {
    "type": "fixed",
    "max_budget_usd": 750,
    "avg_share": 0.65,
    "share_min_usd": 60,
    "share_max_usd": 250,
    "payment_verified": true
  },
  "fetched": 4,
  "matched": 1,
  "projects": [
    {
      "id": 40883592,
      "title": "Assess Load-Bearing Bathroom Walls",
      "age_minutes": 2,
      "bid_avg_usd": 1808.68,
      "share_of_avg_usd": 1175.64,
      "payment_verified": false,
      "pass": false,
      "failed": [
        "max_budget_usd",
        "share_max_usd",
        "payment_verified"
      ]
    },
    {
      "id": 40883596,
      "title": "Commission Sales for Birth Charts",
      "age_minutes": 6,
      "bid_avg_usd": null,
      "share_of_avg_usd": null,
      "payment_verified": true,
      "pass": false,
      "failed": [
        "avg_share_no_bids_yet"
      ]
    },
    {
      "id": 40883594,
      "title": "Legal Thriller Marketing Expert",
      "age_minutes": 7,
      "bid_avg_usd": 345,
      "share_of_avg_usd": 224.25,
      "payment_verified": true,
      "pass": true,
      "failed": null
    },
    {
      "id": 40873954,
      "title": "High-End Photoshop Retoucher – Denim Texture Layering & Advanced Image Manipulation",
      "age_minutes": 11,
      "bid_avg_usd": 185.41,
      "share_of_avg_usd": 120.52,
      "payment_verified": false,
      "pass": false,
      "failed": [
        "payment_verified"
      ]
    }
  ]
}
```

A posting with no bids yet has no average, so a rule with `--avg-share` holds it back as `avg_share_no_bids_yet` until the first bid arrives. Budgets and averages are compared in USD with the exchange rate the API returns for the posting's currency.

### One posting in full

```bash
freelancer-pp-cli project 40883592 --json
```

```json
{
  "id": 40883592,
  "title": "Assess Load-Bearing Bathroom Walls",
  "url": "https://www.freelancer.com/projects/architecture/Assess-Load-Bearing-Bathroom-Walls",
  "age_minutes": 2,
  "posted_at": "2026-12-25T22:14:37Z",
  "type": "fixed",
  "currency": "USD",
  "budget_min": 1500,
  "budget_max": 3000,
  "budget_max_usd": 3000,
  "bid_count": 19,
  "bid_avg": 1808.68,
  "bid_avg_usd": 1808.68,
  "payment_verified": false,
  "employer_country": "United States",
  "employer_reviews": 0,
  "employer_rating": 0,
  "preferred_freelancers_only": false,
  "sealed": false,
  "nda": false,
  "qualification_required": false,
  "language": "en",
  "skills": [
    "Building Architecture",
    "Structural Engineering",
    "Architecture"
  ],
  "description": "I need an assessment of whether the first-floor bathroom walls can be removed or opened up without affecting the structural load of the house.\n\nThe home has a central second-floor hallway running west to east, with two bathrooms at the east …",
  "status": "open",
  "bid_period_days": 7,
  "employer_city": "Ontario",
  "hire_me": false
}
```

### The bids on a posting

```bash
freelancer-pp-cli bids 40883592 --json
```

```json
{
  "bids": [
    {
      "bid_id": 0,
      "bidder_id": 0,
      "bidder": "bidder_1",
      "bidder_country": "India",
      "amount": null,
      "amount_usd": null,
      "amount_sealed": true,
      "share_of_average": null,
      "days": 7,
      "minutes_after_posting": 0,
      "bidder_reviews": 2,
      "bidder_rating": 3.65,
      "sponsored": false,
      "highlighted": false,
      "retracted": false
    },
    {
      "bid_id": 0,
      "bidder_id": 0,
      "bidder": "bidder_2",
      "bidder_country": "Ukraine",
      "amount": 1500,
      "amount_usd": 1500,
      "amount_sealed": false,
      "share_of_average": 0.83,
      "days": 3,
      "minutes_after_posting": 0,
      "bidder_reviews": 3,
      "bidder_rating": 5,
      "sponsored": false,
      "highlighted": false,
      "retracted": false
    }
  ],
  "posted_at": "2026-12-25T22:14:37Z",
  "project_id": 40883592,
  "summary": {
    "average": 1808.68,
    "bid_count_reported": 19,
    "bids_in_first_10_min": 19,
    "bids_read": 19,
    "currency": "USD",
    "first_bid_minutes": 0,
    "highest": 2500,
    "lowest": 1500,
    "median": 1500,
    "project_age_minutes": 2,
    "sealed_bids": 9
  },
  "title": "Assess Load-Bearing Bathroom Walls"
}
```

A bidder can seal a bid; the API then gives no amount (`amount_sealed: true`) and the bid is left out of the median, lowest and highest.

### Search without a time window

```bash
freelancer-pp-cli find --query wordpress --type fixed --limit 5 --json
freelancer-pp-cli projects search-jobs --query laravel --json     # skill ids for --skills
freelancer-pp-cli find --skills 69 --languages es --max-budget-usd 500 --json
```

### A local copy with offline search

```bash
freelancer-pp-cli sync                                   # open projects, skills, categories, currencies
freelancer-pp-cli search "shopify" --data-source local --json
```

## Endpoints

All of these answered without a token when this was written. Paths are under `https://www.freelancer.com/api`.

| Endpoint | Command | Token |
|---|---|---|
| `GET /projects/0.1/projects/active/` | `fresh`, `find`, `projects search-active` | none |
| `GET /projects/0.1/projects/{id}/` | `project`, `projects get` | none |
| `GET /projects/0.1/projects/{id}/bids/` | `bids`, `projects list-bids` | none |
| `GET /projects/0.1/jobs/`, `/jobs/search/` | `projects list-jobs`, `projects search-jobs` | none |
| `GET /projects/0.1/categories/`, `/budgets/`, `/currencies/` | `projects list-categories`, `list-budgets`, `list-currencies` | none |
| `GET /projects/0.1/reviews/` | `projects list-reviews` | none |
| `GET /users/0.1/users/{id}/`, `/users/directory/`, `/reputations/` | `users get`, `users search-freelancers`, `users get-reputations` | none |
| `GET /contests/0.1/contests/active/` | `contests` | none |
| `GET /common/0.1/countries/`, `/timezones/` | `common list-countries`, `common list-timezones` | none |
| `GET /projects/0.1/bids/` (bids across projects) | not included | needs token |
| `GET /users/0.1/self/` | not included | needs token |
| `GET /messages/0.1/threads/` | not included | needs token |
| Anything that writes (bid, message, post a project) | not included, and refused by the client | needs token |

Without a token the API leaves out the employer's user id; `owner_info` still carries the employer's city, country, reviews and payment verification.

## Usage

Run `freelancer-pp-cli --help` for the full command reference and flag list.

## Paths & environment variables

This CLI separates local files into four path kinds:

| Kind | Contents |
|------|----------|
| `config` | User-editable settings such as `config.toml` and saved profiles |
| `data` | Durable local data such as `data.db` |
| `state` | Runtime state such as persisted queries, jobs, and `teach.log` |
| `cache` | Regenerable HTTP/cache files |

Each kind resolves independently. The ladder is:

1. Per-kind env var: `FREELANCER_CONFIG_DIR`, `FREELANCER_DATA_DIR`, `FREELANCER_STATE_DIR`, or `FREELANCER_CACHE_DIR`
2. `--home <dir>` for this invocation
3. `FREELANCER_HOME` for a flat relocated root
4. XDG env vars: `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME`, `XDG_CACHE_HOME`
5. Platform defaults matching existing installs

For containers and agent sandboxes, prefer a single relocated root:

```bash
export FREELANCER_HOME=/srv/freelancer
freelancer-pp-cli doctor
```

Under `FREELANCER_HOME=/srv/freelancer`, the four dirs resolve to `/srv/freelancer/config`, `/srv/freelancer/data`, `/srv/freelancer/state`, and `/srv/freelancer/cache`.

On Windows, set the same variable in PowerShell:

```powershell
$env:FREELANCER_HOME = "C:\srv\freelancer"
freelancer-pp-cli doctor
```

Under `$env:FREELANCER_HOME = "C:\srv\freelancer"`, the four dirs resolve to `C:\srv\freelancer\config`, `C:\srv\freelancer\data`, `C:\srv\freelancer\state`, and `C:\srv\freelancer\cache`.

MCP servers do not receive CLI flags from the host. Put relocation in the host `env` block:

```json
{
  "mcpServers": {
    "freelancer": {
      "command": "freelancer-pp-mcp",
      "env": {
        "FREELANCER_HOME": "/srv/freelancer"
      }
    }
  }
}
```

Precedence matters in fleets: an ambient per-kind variable such as `FREELANCER_DATA_DIR` overrides an explicit `--home` for that kind. Use `FREELANCER_HOME` or the per-kind variables for durable fleet relocation; treat `--home` as the weaker per-invocation lever.

Relocation is one-way. Unsetting `FREELANCER_HOME` does not move files back to platform defaults, and `doctor` cannot find files left under a former root. Move the files manually before unsetting relocation variables.

Existing installs keep working because the platform-default rung matches the legacy layout. Run `freelancer-pp-cli doctor --fail-on warn` to check path warnings in automation.

### Local data

Reads are saved locally by default: in `--data-source auto` mode every successful read is also written to the SQLite store (`data.db`, or `data-<hash>.db` per credential) in the data directory. GET responses are cached for five minutes under `http/` in the cache directory. The learn journal lives under `learn/` in the state directory. `freelancer-pp-cli doctor` prints the resolved paths, every store file, and the response-cache size.

None of it is encrypted. New files are created owner-only; beyond that the data relies on OS account permissions and full-disk encryption (FileVault, BitLocker, LUKS).

- **Erase it:** `freelancer-pp-cli local-data purge` lists the store files, response cache, and learn journal it would delete; add `--yes` to delete them, or `--only store|cache|journal` to narrow it. Config and credentials are kept.
- **Run without a local copy:** set `FREELANCER_NO_LOCAL_DATA=1`. Reads go to the API (`--data-source live`; `--data-source local` still reads an existing store), the response cache is off (`--no-cache`), nothing new is written to the store, and `sync` and `workflow archive` refuse to run. Set it in an MCP host's `env` block and every command the server runs inherits it.
- **Choose the read source without flags:** `FREELANCER_DATA_SOURCE=auto|live|local` sets the `--data-source` default; an explicit flag wins.

## Commands

### common

Manage common

- **`freelancer-pp-cli common list-countries`** - List countries
- **`freelancer-pp-cli common list-timezones`** - List timezones

### contests

Manage contests

- **`freelancer-pp-cli contests`** - Search contests that are open for entries

### projects

Manage projects

- **`freelancer-pp-cli projects get`** - Get one project with its description, budget, bid statistics and employer
- **`freelancer-pp-cli projects list-bids`** - List the bids placed on a project
- **`freelancer-pp-cli projects list-budgets`** - List the standard budget ranges per currency and project type
- **`freelancer-pp-cli projects list-categories`** - List top-level work categories
- **`freelancer-pp-cli projects list-currencies`** - List currencies with their exchange rate to USD
- **`freelancer-pp-cli projects list-jobs`** - List skills (jobs), optionally by name, id or category
- **`freelancer-pp-cli projects list-reviews`** - List reviews given to users or left on projects
- **`freelancer-pp-cli projects search-active`** - Search projects that are open for bidding
- **`freelancer-pp-cli projects search-jobs`** - Search skills (jobs) by text

### users

Manage users

- **`freelancer-pp-cli users get`** - Get a public user profile
- **`freelancer-pp-cli users get-reputations`** - Get reputation figures for one or more users
- **`freelancer-pp-cli users search-freelancers`** - Search the freelancer directory


### Self-learning loop

This CLI caches per-question discovery so repeat queries skip the walk and structurally similar queries get answered via entity substitution. The loop also self-captures: every invocation is journaled locally, and failed-flag corrections plus fresh teaches surface as candidates on the next `recall` for confirm/reject judgment. Agents call `recall` before discovery and fire `teach &` after answering. See the `## Automatic learning` section in `SKILL.md` for the full protocol.

- **`freelancer-pp-cli recall <query>`** - Look up cached resources for a query before running discovery
- **`freelancer-pp-cli teach`** - Record a query -> resource mapping (silent on success, safe to background with `&`)
- **`freelancer-pp-cli learnings list`** - Inspect taught rows
- **`freelancer-pp-cli learnings forget <query>`** - Undo a teach
- **`freelancer-pp-cli learnings candidates`** - List auto-captured candidates awaiting confirm/reject
- **`freelancer-pp-cli learnings stats`** - Local loop metrics: recall hit rate, teach-to-reuse, playbook resolution, candidate counts
- **`freelancer-pp-cli teach-pattern`** - Install a query/resource template up front
- **`freelancer-pp-cli teach-lookup`** - Add an entity mapping (e.g. country code, team alias) for pattern substitution

Pass `--no-learn` or set `FREELANCER_NO_LEARN=true` to disable the loop for deterministic flows.

The local store's schema version stamp is one-way: once this version of `freelancer-pp-cli` opens the database, older binaries refuse it with a version error — upgrade the binary rather than downgrading.

## Output Formats

```bash
# Human-readable table (default in terminal, JSON when piped)
freelancer-pp-cli fresh --minutes 60 --json

# JSON for scripting and agents
freelancer-pp-cli fresh --minutes 60 --json --json
# Filter to specific fields
freelancer-pp-cli fresh --minutes 60 --json --json --select request_id,result,status

# Dry run — show the request without sending
freelancer-pp-cli fresh --minutes 60 --json --dry-run

# Agent mode — JSON + compact + no prompts in one flag
freelancer-pp-cli fresh --minutes 60 --json --agent
```

`--csv` prefixes a leading `'` on cells and header keys that start with `=`, `+`, `-`, `@`, a tab, or a line break (including fullwidth `＝＋－＠`) so a spreadsheet does not run them as formulas. Plain signed numbers such as `-5` and `+2.5e3` are left unchanged.

## Agent Usage

This CLI is designed for AI agent consumption:

- **Non-interactive** - never prompts, every input is a flag
- **Pipeable** - `--json` output to stdout, errors to stderr
- **Filterable** - `--select <field>[,<field>...]` returns only fields you need
- **Previewable** - `--dry-run` shows the request without sending
- **Read-only by default** - this CLI does not create, update, delete, publish, send, or mutate remote resources
- **Offline-friendly** - sync/search commands can use the local SQLite store when available
- **Agent-safe by default** - no colors or formatting unless `--human-friendly` is set

Exit codes: `0` success, `2` usage error, `3` not found, `5` API error, `7` rate limited or blocked, `8` async job submitted but not finished (rerun the printed recovery command; do not resubmit), `10` config error.

## Health Check

```bash
freelancer-pp-cli doctor
```

Verifies configuration and connectivity to the API.

## Configuration

Run `freelancer-pp-cli doctor` to see the resolved config, data, state, and cache directories. The platform-default config path is `~/.config/freelancer-pp-cli/config.toml` on macOS/Linux and `%USERPROFILE%\.config\freelancer-pp-cli\config.toml` on Windows; `--home`, `FREELANCER_HOME`, and per-kind env vars can relocate it.

Static request headers can be configured under `headers`; per-command header overrides take precedence.

`--ca-cert`, `FREELANCER_CA_CERT`, or `ca_cert` adds a PEM CA bundle to the system trust roots. `--tls-server-name`, `FREELANCER_TLS_SERVER_NAME`, or `tls_server_name` is the name checked against the certificate when the dialed address does not match it. Precedence is flag, then environment, then the config file. A config file other users can change does not supply these settings. Certificate verification failures are not retried.

## Troubleshooting
**Not found errors (exit code 3)**
- Check the resource ID is correct
- Run the `list` command to see available items

---

Generated by [CLI Printing Press](https://github.com/mvanhorn/cli-printing-press)
