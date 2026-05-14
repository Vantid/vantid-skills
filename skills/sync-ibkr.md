---
name: sync-ibkr
description: Sync Interactive Brokers portfolio values into WealthWatcher (read-only v0). Use when the user types /sync-ibkr, asks to "sync IBKR", or asks to update their Interactive Brokers holdings in WealthWatcher. Updates current_value only; does not create assets or record transactions.
---

# Sync Interactive Brokers → WealthWatcher (v0, read-only)

You are syncing the user's Interactive Brokers portfolio values into WealthWatcher.

## Scope of v0 — read this before doing anything

- **In scope:** Update `current_value` on assets that **already exist** in WealthWatcher, matched by ticker.
- **Out of scope (v0):** Creating new assets, recording transactions, modifying share lots/milestones, handling options/bonds/futures/forex, FX conversion, deleting anything.
- **Required behavior:** Always show a diff and get explicit user confirmation before writing.

If the user asks for any out-of-scope behavior, tell them this is v0 and point them at the repo's roadmap. Do not improvise — read-only value sync only.

## Tools you may use in this skill

- `Bash` (only for `curl` against `https://localhost:5000` — the IBKR Client Portal Gateway)
- `mcp__wealthwatcher__search_assets`
- `mcp__wealthwatcher__update_value` (always with `dryRun: true` first, then `dryRun: false` after user confirms)
- `AskUserQuestion` (for confirmation and disambiguation)

**Do not call any other `mcp__wealthwatcher__*` tool from this skill.** Especially: no `create_asset`, no `update_asset`, no `delete_asset`, no `record_transaction`, no `record_value_snapshot`, no `add_share_milestone`.

## Step 0 — Verify prerequisites

Run these checks in order. If any fails, stop and give the user the exact remediation step.

### 0a. Is the IBKR Client Portal Gateway running?

```bash
curl -sk -o /dev/null -w "%{http_code}" --max-time 3 https://localhost:5000/v1/api/one/user
```

- If the command errors with `Connection refused` / `Couldn't connect` / exits non-zero with no HTTP code → gateway is not running.
- If you get HTTP 200, 401, or 503 → gateway is running (auth check happens next).

**If not running, tell the user:**

> The IBKR Client Portal Gateway isn't running on `localhost:5000`. To start it:
>
> 1. Download from <https://www.interactivebrokers.com/en/trading/ib-api.php#client-portal-api> (Client Portal Gateway, not TWS).
> 2. Unzip somewhere stable (e.g. `~/ibkr-gateway/`).
> 3. From that folder, run:
>    - macOS/Linux: `bin/run.sh root/conf.yaml`
>    - Windows: `bin\run.bat root\conf.yaml`
> 4. Open <https://localhost:5000> in your browser, accept the self-signed cert, and log in with your IBKR credentials.
> 5. Re-run `/sync-ibkr` here.
>
> Do NOT try to start the gateway yourself — it has to run in the user's own terminal so they can see auth prompts.

Then stop.

### 0b. Is the gateway authenticated?

```bash
curl -sk -X POST https://localhost:5000/v1/api/iserver/auth/status
```

Parse the JSON response. You need `authenticated: true` AND `connected: true`.

- Both true → proceed.
- `authenticated: false` → user needs to log in. Tell them: "Open <https://localhost:5000>, log in, then re-run `/sync-ibkr`." Then stop.
- `authenticated: true, connected: false` → try one reauth:
  ```bash
  curl -sk -X POST https://localhost:5000/v1/api/iserver/reauthenticate
  ```
  Then re-check auth status. If still not both true, ask user to re-login in browser. Then stop.

### 0c. Is the WealthWatcher MCP available?

Confirm the `mcp__wealthwatcher__search_assets` tool is actually callable in your current session. If not, tell the user: "The WealthWatcher MCP server isn't configured. Add it to your Claude Code MCP config first (see the wealthwatcher repo docs), then re-run." Stop.

## Step 1 — Pick an account

```bash
curl -sk https://localhost:5000/v1/api/portfolio/accounts
```

Response is a JSON array of accounts. Each has `accountId` (e.g. `"U1234567"`) and `accountTitle`.

- Exactly one account → use its `accountId` and tell the user which one you picked.
- Multiple accounts → use `AskUserQuestion` to let the user pick. Show `accountId` + `accountTitle` in each option label.
- Zero accounts → tell the user the gateway returned no accounts and stop. Likely a paper/live mismatch.

Save the chosen `accountId` for the rest of the run.

## Step 2 — Fetch all positions (paginated)

The IBKR positions endpoint paginates at 30 items per page, with a 0-indexed page number.

```bash
curl -sk "https://localhost:5000/v1/api/portfolio/<ACCOUNT_ID>/positions/0"
curl -sk "https://localhost:5000/v1/api/portfolio/<ACCOUNT_ID>/positions/1"
# ... keep going until a page returns fewer than 30 items, or an empty array
```

Cap at 10 pages (300 positions) as a sanity limit — if you hit that, tell the user and ask whether to continue.

Each position object includes (at minimum): `conid`, `contractDesc`, `ticker`, `position`, `mktPrice`, `mktValue`, `currency`, `assetClass`.

## Step 3 — Filter

Keep only positions where:
- `assetClass === "STK"` (stocks only in v0)
- `position !== 0` (skip closed positions still in the response)
- `mktValue` is a finite number > 0

Note (do not act on, just remember for the report): how many positions you dropped at this step, and why. The user wants to see what got skipped.

## Step 4 — Normalize tickers

Convert IBKR ticker conventions to WealthWatcher conventions before searching:

- Replace single internal spaces with `.` (e.g. `BRK B` → `BRK.B`, `BF B` → `BF.B`).
- Strip leading/trailing whitespace.
- Uppercase.
- If `ticker` is missing or empty, fall back to `contractDesc` and try the same normalization.

## Step 5 — Match each position to a WealthWatcher asset

For each normalized ticker, call:

```
mcp__wealthwatcher__search_assets({ query: "<TICKER>" })
```

`search_assets` returns top-5 fuzzy matches with scores. Apply this matching logic:

- **Exact ticker match** in the results (case-insensitive) → that's the match. Use it.
- **No result whose ticker exactly matches** → bucket as **Unmatched** (do not guess based on name similarity).
- **Multiple results with the same exact ticker** → bucket as **Ambiguous** (user disambiguates manually; skip in v0).

Record per position: `{ ibkr_ticker, ibkr_mkt_value, ibkr_currency, ww_asset_id?, ww_current_value?, bucket }`.

## Step 6 — Currency safety check

For each matched position, compare `ibkr_currency` against the WW asset's currency (from `search_assets` result if present; otherwise treat as unknown).

- Same currency → eligible to update.
- Different currency, or WW currency unknown → bucket as **Currency-mismatch** and skip in v0. FX conversion is out of scope for v0.

## Step 7 — Build the dry-run diff

For every eligible matched position, call:

```
mcp__wealthwatcher__update_value({
  assetId: "<ww_asset_id>",
  value: <ibkr_mkt_value>,
  dryRun: true
})
```

Collect the dry-run results. Then print a single consolidated preview to the user, formatted like:

```
IBKR → WealthWatcher sync preview (account U1234567 / Margin)

WILL UPDATE on confirm (12 assets):
  AAPL    WW $12,450.00  →  IBKR $13,210.55   (+$760.55, +6.11%)
  MSFT    WW  $8,200.00  →  IBKR  $8,195.10   ($-4.90, -0.06%)
  ...
  Net change: +$2,103.40

SKIPPED — ambiguous (2):
  GOOGL   3 WW assets match this ticker — disambiguate in WW first
  ...

SKIPPED — not in WealthWatcher (3):
  TSLA    qty 12, mktValue $2,847.20
  ...

SKIPPED — currency mismatch (1):
  RY.TO   IBKR CAD, WW USD — FX conversion out of scope for v0

SKIPPED — non-stock (filtered earlier): 4 positions (options/bonds/etc.)
```

Use the user's locale-appropriate currency formatting if obvious from the WW asset; otherwise use the IBKR currency.

## Step 8 — Ask for confirmation

Use `AskUserQuestion` with a single yes/no question:

> "Apply these 12 value updates to WealthWatcher?"

Options:
1. Yes, apply all
2. No, cancel

Do **not** offer partial-apply in v0. Either all or none.

If user picks "No, cancel": tell them nothing was changed and stop.

## Step 9 — Apply updates

For each eligible matched position, call `update_value` again with `dryRun: false`:

```
mcp__wealthwatcher__update_value({
  assetId: "<ww_asset_id>",
  value: <ibkr_mkt_value>,
  dryRun: false
})
```

Apply sequentially (not in parallel — easier to recover from partial failures).

If any single call errors:
- Stop immediately. Do not continue with the remaining assets.
- Report exactly which assets were updated successfully and which one failed, including the error message.
- Do NOT attempt to roll back successful updates. Tell the user they can re-run `/sync-ibkr` after fixing the error and only the still-stale assets will appear in the next diff.

## Step 10 — Final summary

Print one short summary:

```
Done. Updated 12 assets in WealthWatcher.
Skipped: 2 ambiguous, 3 not-in-WW, 1 currency mismatch, 4 non-stock.

Next steps (if you care):
  - The 3 unmatched positions exist in IBKR but not in WealthWatcher. Add them in WW manually if you track them.
  - Ambiguous tickers usually mean duplicate WW assets — clean those up in WW.
  - Currency-mismatch and transactions sync are on the v0.1+ roadmap.
```

## Hard rules — do not violate

1. **Read-only:** never call `create_asset`, `update_asset`, `delete_asset`, `record_transaction`, `record_value_snapshot`, `add_share_milestone`, or any other write tool besides `update_value`.
2. **Confirm-before-write:** never call `update_value` with `dryRun: false` without an explicit user yes in this run. A previous run's confirmation does not carry over.
3. **No credential handling:** the gateway owns auth. Never ask the user for their IBKR username/password. Never read or write any cookie, session, or token from disk.
4. **Localhost only:** every `curl` in this skill must target `https://localhost:5000`. If you ever feel the urge to call a different host, you are doing something wrong — stop.
5. **No silent fallbacks:** if a step fails, surface the error to the user and stop. Do not "try a workaround." Read-only sync where the user has full visibility is the entire point.
