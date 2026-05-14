# vantid-skills

Claude Code skills that connect external services (brokerages, banks, etc.) to [WealthWatcher](https://github.com/) via its MCP server.

Each skill is a markdown playbook. You drop it into your Claude Code skills folder, then trigger it with a slash command. Claude reads the playbook and walks through the integration steps — fetching data from the external service, reconciling it with WealthWatcher, and showing you a diff before any writes.

## Why a skill-based approach

- **No custodial credentials.** Your brokerage API keys and session tokens stay on your machine. We don't host anything.
- **Auditable.** Every skill is a markdown file you can read end-to-end before installing.
- **Composable with WealthWatcher's MCP.** Skills call the WW MCP server directly for writes, so the same auth/permission model you already use applies.
- **No infrastructure cost.** Plaid/SnapTrade-style aggregators charge per-account fees. This is free and works with broker APIs directly.

The tradeoff: you need Claude Code installed and the WW MCP configured. This is a **power-user path**, not a polished consumer feature.

## Skills

| Skill | Status | What it does |
|---|---|---|
| [`sync-ibkr`](skills/sync-ibkr.md) | **v0 — read-only** | Pulls stock positions from Interactive Brokers (via Client Portal Gateway) and updates `current_value` on already-existing WealthWatcher assets. Does not create assets or record transactions. |

### Roadmap

- **v0.1 — `sync-ibkr`:** auto-create unmatched positions; multi-currency handling with FX conversion.
- **v0.2 — `sync-ibkr`:** transaction sync (requires idempotency keys on `record_transaction` in the WW MCP).
- **v0.3 — `sync-ibkr`:** options, bonds, futures support.
- **v1.0 — `sync-etrade`:** E*TRADE equivalent. Note: E*TRADE OAuth tokens expire daily, so the auth UX is fundamentally worse than IBKR's.
- **v1.x — others:** Schwab/Fidelity have no public retail APIs and are unlikely to be supported via this approach. Coinbase, Kraken, and other crypto exchanges are good candidates.

## Install

See [INSTALL.md](INSTALL.md).

## Prerequisites

- [Claude Code](https://claude.com/claude-code) installed.
- WealthWatcher MCP server configured in your Claude Code MCP config.
- For each skill, the relevant external service set up (e.g. IBKR Client Portal Gateway for `sync-ibkr`).

## Contributing

Skills follow a few rules:

1. **Read-only first.** Every new skill ships in read-only mode and earns write access incrementally.
2. **Diff before write.** Skills must show the user a preview and get explicit confirmation before any MCP write call.
3. **Localhost or first-party API only.** Skills must not proxy data through any third-party service.
4. **No credential handling in the skill.** Auth lives outside (gateway, OS keychain, `.env`) — the skill never reads or writes a credential.
5. **Self-contained markdown.** A skill is one file. If it needs a helper script, the script lives in this repo and the skill's first step is "verify the helper is installed."

Open a PR with a new skill in `skills/<name>.md`, add it to the table above, and bump its entry in the roadmap.

## License

MIT. See [LICENSE](LICENSE).
