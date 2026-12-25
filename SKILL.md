---
name: pp-freelancer
description: "Printing Press CLI for Freelancer.com. Read-only subset of the public Freelancer.com REST API: the endpoints that answer without an OAuth token."
author: "fellowship-dev"
license: "Apache-2.0"
argument-hint: "<command> [args] | install cli|mcp"
allowed-tools: "Read Bash"
metadata:
  openclaw:
    requires:
      bins:
        - freelancer-pp-cli
    install:
      - kind: go
        bins: [freelancer-pp-cli]
        module: github.com/mvanhorn/printing-press-library/library/developer-tools/freelancer/cmd/freelancer-pp-cli
---

# Freelancer.com — Printing Press CLI

## Install from this repository

This CLI is published from its own repository and is not listed in the Printing Press library, so the library installer and `go install` path in the next section do not resolve for it. Install it this way:

1. Download the archive for the system from https://github.com/fellowship-dev/freelancer-pp-cli/releases/latest and check it against `checksums.txt`.
2. Extract `freelancer-pp-cli` and `freelancer-pp-mcp` into a directory on `$PATH` (for example `$HOME/.local/bin`).
3. Verify: `freelancer-pp-cli --version`

To build from source instead (Go 1.26.12 or newer): clone the repository and run `make build build-mcp`; the binaries land in `bin/`.

## Prerequisites: Install the CLI

This skill drives the `freelancer-pp-cli` binary. **You must verify the CLI is installed before invoking any command from this skill.** If it is missing, install it first:

1. Install via the Printing Press installer. It defaults binaries to `$HOME/.local/bin` on macOS/Linux and `%LOCALAPPDATA%\Programs\PrintingPress\bin` on Windows:
   ```bash
   npx -y @mvanhorn/printing-press-library install freelancer --cli-only
   ```
2. Verify: `freelancer-pp-cli --version`
3. Ensure the reported install directory is on `$PATH` for the agent/runtime that will invoke this skill.

If the `npx` install fails (no Node, offline, etc.), fall back to a direct Go install (requires Go 1.26.12 or newer). This installs into `$GOPATH/bin` (default `$HOME/go/bin`), so add that directory to `$PATH` instead:

```bash
go install github.com/mvanhorn/printing-press-library/library/developer-tools/freelancer/cmd/freelancer-pp-cli@latest
```

If `--version` reports "command not found" after install, the runtime cannot see the binary directory on `$PATH`. Do not proceed with skill commands until verification succeeds.

Read-only subset of the public Freelancer.com REST API: the endpoints that answer without an OAuth token. Projects, bids, skills, employers, contests and reference data.

## When Not to Use This CLI

Do not activate this CLI for requests that require creating, updating, deleting, publishing, commenting, upvoting, inviting, ordering, sending messages, booking, purchasing, or changing remote state. This printed CLI exposes read-only commands for inspection, export, sync, and analysis.

`--ca-cert`, `FREELANCER_CA_CERT`, or `ca_cert` adds a PEM CA bundle to the system trust roots. `--tls-server-name`, `FREELANCER_TLS_SERVER_NAME`, or `tls_server_name` is the name checked against the certificate. Precedence is flag, then environment, then the config file. A config file other users can change does not supply these settings. `doctor` reports the trust in use and names the setting that fixes a chain or hostname failure.

## Command Reference

**common** — Manage common

- `freelancer-pp-cli common list-countries` — List countries
- `freelancer-pp-cli common list-timezones` — List timezones

**contests** — Manage contests

- `freelancer-pp-cli contests` — Search contests that are open for entries

**projects** — Manage projects

- `freelancer-pp-cli projects get` — Get one project with its description, budget, bid statistics and employer
- `freelancer-pp-cli projects list-bids` — List the bids placed on a project
- `freelancer-pp-cli projects list-budgets` — List the standard budget ranges per currency and project type
- `freelancer-pp-cli projects list-categories` — List top-level work categories
- `freelancer-pp-cli projects list-currencies` — List currencies with their exchange rate to USD
- `freelancer-pp-cli projects list-jobs` — List skills (jobs), optionally by name, id or category
- `freelancer-pp-cli projects list-reviews` — List reviews given to users or left on projects
- `freelancer-pp-cli projects search-active` — Search projects that are open for bidding
- `freelancer-pp-cli projects search-jobs` — Search skills (jobs) by text

**users** — Manage users

- `freelancer-pp-cli users get` — Get a public user profile
- `freelancer-pp-cli users get-reputations` — Get reputation figures for one or more users
- `freelancer-pp-cli users search-freelancers` — Search the freelancer directory


### Finding the right command

When you know what you want to do but not which command does it, ask the CLI directly:

```bash
freelancer-pp-cli which "<capability in your own words>"
```

`which` resolves a natural-language capability query to the best matching runnable command. Curated features and promoted commands keep their descriptions as ranking boosts, and an exact command path or name outranks a fuzzy match. Exit code `0` means at least one match; exit code `2` means no confident match — fall back to `--help` or use a narrower query. `--json` (and other machine formats) keep that exit-2 contract and write `{"matches":[]}` on stdout so agents can inspect the envelope without treating a miss as success.

## Auth Setup

No authentication required.

Run `freelancer-pp-cli doctor` to verify setup.

## Agent Mode

Add `--agent` to any command. Expands to: `--json --compact --no-input --no-color`.

Global format flags share one contract on promoted, novel, sync, and `--deliver` paths:

- `--json` — one JSON document on stdout (sync progress events go to stderr)
- `--compact` — keep identity/status/timestamp fields; does not change the document vs stream shape
- `--csv` / `--plain` — tabular rows (collection envelopes unwrap to the row array). `--csv` prefixes `'` on a cell or header key that starts with `=`, `+`, `-`, `@`, tab, CR, or LF (fullwidth `＝＋－＠` too) so a spreadsheet does not run it as a formula; a plain signed number such as `-5` or `+2.5e3` is unchanged.
- `--quiet` — one identity value per row, no envelope

- **Pipeable** — JSON on stdout, errors on stderr
- **Filterable** — `--select` keeps a subset of fields. Dotted paths descend into nested structures; arrays traverse element-wise. Critical for keeping context small on verbose APIs:

  ```bash
  freelancer-pp-cli projects get mock-value --agent --select request_id,result,status
  ```
- **Previewable** — `--dry-run` shows the request without sending. A completed dry run exits 0 with `"success": true` and `"dry_run": true` and no HTTP `status`; validation failures still exit non-zero with `"success": false`.
- **Offline-friendly** — sync/search commands can use the local SQLite store when available
- **Non-interactive** — never prompts, every input is a flag
- **Read-only** — do not use this CLI for create, update, delete, publish, comment, upvote, invite, order, send, or other mutating requests

### Response envelope

Commands that read from the local store or the API wrap output in a provenance envelope:

```json
{
  "meta": {"source": "live" | "local", "synced_at": "...", "reason": "..."},
  "results": <data>
}
```

Parse `.results` for data and `.meta.source` to know whether it's live or local. A human-readable `N results (live)` summary is printed to stderr only when stdout is a terminal AND no machine-format flag (`--json`, `--csv`, `--compact`, `--quiet`, `--plain`, `--select`) is set — piped/agent consumers and explicit-format runs get pure JSON on stdout.

On a single list page, `meta.count` is the response `count` when that field is a non-negative integer, and the collection total otherwise. When the response has both a page-size `count` and a separate total, `meta.count` stays the page size and `meta.total_count` is that total. `meta.total_count` stays unset when the response has only one of them.

## Paths and state

Agents should treat the CLI's path resolver as part of the runtime contract:

- Use `--home <dir>` for one invocation, or set `FREELANCER_HOME=<dir>` to relocate all four path kinds under one root.
- Use per-kind env vars only when a specific kind must diverge: `FREELANCER_CONFIG_DIR`, `FREELANCER_DATA_DIR`, `FREELANCER_STATE_DIR`, `FREELANCER_CACHE_DIR`.
- Resolution order is per-kind env var, `--home`, `FREELANCER_HOME`, XDG (`XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME`, `XDG_CACHE_HOME`), then platform defaults.
- `config` contains settings like `config.toml` and profiles. `data` contains durable local data such as `data.db`. `state` contains persisted queries, jobs, and `teach.log`. `cache` contains regenerable HTTP/cache files.
- Run `freelancer-pp-cli doctor --fail-on warn` to surface path warnings. `agent-context` exposes a schema v4 `paths` block for agents that need the resolved dirs.
- For MCP, pass relocation through the MCP host config. The MCP binary does not inherit CLI flags:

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

Fleet precedence: an inherited per-kind env var overrides an explicit `--home` for that kind. Use `FREELANCER_HOME` or per-kind vars as durable fleet levers, and use `--home` only for a single invocation. Relocation is not reversible by unsetting env vars; move files manually before clearing `FREELANCER_HOME`, or `doctor` will not find files left under the former root.

Local data is unencrypted and relies on OS account permissions plus disk encryption. Reads in the default `--data-source auto` mode are written to the SQLite store; GET responses are cached for five minutes under the cache dir. `local-data purge` previews what it would erase (store files, response cache, learn journal) and deletes only with `--yes`; it is not exposed over MCP. `FREELANCER_NO_LOCAL_DATA=1` disables the response cache and store writes, turns `auto` reads into live reads, and blocks `sync` and `workflow archive`; `--data-source local` still reads an existing store, and `FREELANCER_DATA_SOURCE` sets the `--data-source` default.

## Automatic learning

This CLI journals every invocation and learns from it: `recall` returns stored answers, playbooks, and auto-derived candidates; `teach` records your final answer. Pass the user's question to `freelancer-pp-cli recall --agent` before discovery as an argv or MCP argument, never spliced into shell text, and `teach` the answer afterward.

Read [references/automatic-learning.md](references/automatic-learning.md) before you act on a `recall` response, run `teach`, `teach-playbook`, `playbook amend`, or `learnings confirm`/`reject`, or answer a question about this CLI's learnings. It holds the recall envelope, the decision tree, warning meanings, the teach and playbook contracts, and PII rules. If the file is missing, `freelancer-pp-cli agent-context` carries the core rules under `learn_protocol`.

Disable with `--no-learn` on one command or `FREELANCER_NO_LEARN=true` for the environment.

## Agent Feedback

When you (or the agent) notice something off about this CLI, record it:

```
freelancer-pp-cli feedback "the --since flag is inclusive but docs say exclusive"
freelancer-pp-cli feedback --stdin < notes.txt
freelancer-pp-cli feedback list --json --limit 10
```

Entries are stored locally as `feedback.jsonl` under the resolved data dir. They are never POSTed unless `FREELANCER_FEEDBACK_ENDPOINT` is set AND either `--send` is passed or `FREELANCER_FEEDBACK_AUTO_SEND=true`. Default behavior is local-only.

Write what *surprised* you, not a bug report. Short, specific, one line: that is the part that compounds.

## Output Delivery

Every command accepts `--deliver <sink>`. The output goes to the named sink in addition to (or instead of) stdout, so agents can route command results without hand-piping. Three sinks are supported:

| Sink | Effect |
|------|--------|
| `stdout` | Default; write to stdout only |
| `file:<path>` | Atomically write output to `<path>` as a private 0600 file (exclusive randomly named temp in the destination directory, then rename; a planted symlink is not followed). Binary-response commands write decoded payload bytes (not the base64 JSON envelope) and print a small JSON receipt on stdout; `--json`/`--csv` do not refuse when this sink is set. |
| `webhook:<url>` | POST the output body to the URL (`application/json`). Redirects are not followed; a 3xx response fails the delivery and the body is not sent to the `Location`. |

Unknown schemes are refused with a structured error naming the supported set. Webhook failures, including redirects, return non-zero and log the URL and HTTP status on stderr.

## Named Profiles

A profile is a saved set of flag values, reused across invocations. Use it when a scheduled or recurring agent reuses the same saved flags while providing different input each run.

```
freelancer-pp-cli profile save briefing --json
freelancer-pp-cli --profile briefing projects get mock-value
freelancer-pp-cli profile list --json
freelancer-pp-cli profile show briefing
freelancer-pp-cli profile delete briefing --yes
```

Explicit flags always win over profile values; profile values win over defaults. `agent-context` lists all available profiles under `available_profiles` so introspecting agents discover them at runtime.

## Async Jobs

For endpoints that submit long-running work, the generator detects the submit-then-poll pattern (a `job_id`/`task_id`/`operation_id` field in the response plus a sibling status endpoint) and wires up three extra flags on the submitting command:

| Flag | Purpose |
|------|---------|
| `--wait` | Block until the job reaches a terminal status instead of returning the job ID immediately |
| `--wait-timeout` | Maximum wait duration (default 10m, 0 means no timeout) |
| `--wait-interval` | Initial poll interval (default 2s; grows with exponential backoff up to 30s) |

Use async submission without `--wait` when you want to fire-and-forget; use `--wait` when you want one command to return the finished artifact.

If `--wait` times out or polling fails after the job was accepted, the command exits `8` and prints the job ID plus a recovery command that fetches the result. The job may still be running and may already be billed, so run the recovery command instead of resubmitting.

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 2 | Usage error (wrong arguments) |
| 3 | Resource not found |
| 5 | API error (upstream issue) |
| 7 | Rate limited or blocked by a firewall or bot challenge (back off; do not retry immediately) |
| 8 | Async job submitted but not finished (run the printed recovery command; do not resubmit) |
| 10 | Config error |

## Argument Parsing

Parse `$ARGUMENTS`:

1. **Empty, `help`, or `--help`** → show `freelancer-pp-cli --help` output
2. **Starts with `install`** → ends with `mcp` → MCP installation; otherwise → see Prerequisites above
3. **Anything else** → Direct Use (execute as CLI command with `--agent`)

## MCP Server Installation

1. Install the MCP server:
   ```bash
   go install github.com/mvanhorn/printing-press-library/library/developer-tools/freelancer/cmd/freelancer-pp-mcp@latest
   ```
2. Register with Claude Code:
   ```bash
   claude mcp add freelancer-pp-mcp -- freelancer-pp-mcp
   ```
3. Verify: `claude mcp list`

For a remote host, `freelancer-pp-mcp --transport http` requires `FREELANCER_MCP_HTTP_TOKEN` set to at least 32 characters (callers send `Authorization: Bearer <token>`; `openssl rand -hex 32` prints 64 hex characters and meets that minimum), binds `127.0.0.1:7777` by default, and needs `--tls-cert`/`--tls-key` for any non-loopback `--addr`. Requests with no `Origin` header are accepted. Loopback origins are accepted; any other `Origin` is refused unless listed in `FREELANCER_MCP_HTTP_ALLOWED_ORIGINS` (comma-separated `scheme://host[:port]` values). Behind a same-machine reverse proxy (Tailscale Funnel, cloudflared), list its public hostnames in `FREELANCER_MCP_HTTP_ALLOWED_HOSTS` (comma-separated bare hostnames) or every proxied request gets `403 invalid Host header`. `FREELANCER_MCP_READ_ONLY=1` drops mirrored write commands (local-write commands that only touch the CLI's own learn store stay) and makes the raw execute tool refuse state-changing calls.

## Direct Use

1. Check if installed: `which freelancer-pp-cli`
   If not found, offer to install (see Prerequisites at the top of this skill).
2. Match the user query to the best command from the Unique Capabilities and Command Reference above.
3. Execute with the `--agent` flag:
   ```bash
   freelancer-pp-cli <command> [subcommand] [args] --agent
   ```
4. If ambiguous, drill into subcommand help: `freelancer-pp-cli <command> --help`.
