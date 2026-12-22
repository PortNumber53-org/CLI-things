# CLI-things

## Goal

CLI-things is a personal toolbox of small command-line tools for everyday development and operations work. It covers PostgreSQL administration, environment file sanitizing, IP address tracking, Cloudflare DNS backups, and small AI and formatting helpers. The tools live in one repository so they can share configuration code, tests, and deployment scripts.

## Existing Features

- `env-anonymizer` reads `.env` and optional `.env.local`, replaces secret values with placeholders, and writes `_env.example` while keeping comments and blank lines.

- `dbtool` lists, dumps, imports with overwrite, resets, and queries PostgreSQL databases, with aliases, help, version, verbose diagnostics, and optional JSON query output.

- Shared config resolution walks up the directory tree to collect `.env` files, reads `config.ini`, and gives command-line environment variables the highest priority.

- `dbconf` is a reusable Go package for connecting to configured databases and resolving default database names.

- `publicip` queries several public IP providers in parallel, supports IPv4 and IPv6 preference and timeouts, stores IP history in PostgreSQL, and syncs Cloudflare A records for configured targets.

- `publicip` DNS history helpers seed `dns_targets`, collect current Cloudflare records into `dns_history`, update records only when the IP changes, and support forced updates.

- `internalip` lists non-loopback internal IPv4 and IPv6 addresses with interface, MAC, and device details, supports JSON output, and stores per-device history.

- `cloudflare-backup` reads Cloudflare accounts, zones, and DNS records and stores backups plus run history in PostgreSQL through `dbconf`.

- `xata2pg` exports Xata Postgres databases from DSNs and recreates schema and data on a standard PostgreSQL server.

- `go-cli-agent` is a small Go CLI chat client for OpenRouter-compatible APIs, `python-formatter-thing` checks and auto-fixes Python rules from a JSON rule file, and `line_counter.py` counts lines recursively and shows the largest files.

- Systemd services and timers schedule IP tracking and Cloudflare backups; a Jenkins pipeline deploys `publicip`; a GitHub Actions workflow runs Go tests with and without the race detector.

## Next Steps

1. **Single entry command**: Add one installable command (for example `cli-things db list`) that dispatches to each tool, plus Homebrew and `go install` instructions. This makes the toolkit easier to find and use outside the author's machines.

2. **Cloudflare backup restore**: Add a restore command that compares stored records with live DNS and applies changes only after confirmation. This turns the backup tables into a real recovery plan.

3. **Backup schedules and failure alerts**: Ship systemd timers for `cloudflare-backup` and send a short summary or failure alert. This catches expired API tokens and missing backups early.

4. **dbtool safety and output formats**: Add CSV output, a dry-run mode for imports, and a guard that blocks resets unless the database is on an allowlist. This makes the tool safer for shared and production databases.

5. **Config doctor command**: Add a `doctor` command that lists the `.env` files, `config.ini` files, and variables found by `dbconf`, with secret values masked. This shortens debugging for every tool that shares config loading.

6. **More tests and versioned releases**: Cover config precedence, Cloudflare retry paths, and formatter rules with tests, then publish tagged binaries. This makes changes safer and lets users pin versions.

7. **Cross-platform packages**: Provide Docker images and downloadable Linux and macOS builds. This lets people try the tools without installing Go or Python.

8. **Better agent experience**: Add conversation history and configurable endpoints to `go-cli-agent`, and include example prompts in the docs. This makes it useful as a daily helper instead of a demo.
