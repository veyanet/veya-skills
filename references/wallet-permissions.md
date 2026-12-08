# Wallet permissions, tasks, activity and progress numbers

> **Status:** these 23 tools ship in `@veyanet/mcp` (since 1.3.0) and on `mcp.veyanet.tech`. Wallet permissions are on for Robinhood Chain mainnet (since 8 Dec 2026): an agent can spend from the user's own wallet under a permission the user grants, with a cap per day or week, allowed payees, an end date and a maximum number of uses. The user can pause, resume or revoke it. A server without a spending key answers `DELEGATE_NOT_CONFIGURED` and nothing can be spent. If a tool is missing from `tools/list`, say so plainly and do not improvise with other tools.

VEYA is the trust layer for AI agents that touch money: **allow** the payees and apps the user chose, **limit** by cap, end date and number of uses, **block** everything else, and **prove** each step with a receipt.

## Custody rules (never break these)

- VEYA is **non-custodial**. Funds stay in the user's wallet. No tool here accepts a private key, and you must never ask for one.
- Any step that grants, upgrades or revokes is **signed or sent by the user's own wallet**. The tool returns a permission request for the wallet (`wallet_requestExecutionPermissions`) or a transaction to send. You relay it and wait.
- **Pause is not revoke.** Pause is a VEYA-side switch. Only `disableDelegation`, sent from the user's wallet and confirmed, removes a permission on chain.
- The deposit ledger is dev/test only. Never present it as how production pays.

## Flow

1. `veya_permissions_config` and `veya_permissions_account`: is the network set up, and is the wallet a smart account yet?
2. If it is not: the user's wallet sends the EIP-7702 upgrade, then `veya_wallet_upgrade_confirm`.
3. `veya_permission_request` with `agentId`, `periodAmountWei`, `periodSec`, `targets`, `expiresAt` and optionally `maxUses`. Show the user the plain-language preview, pass the returned request to their wallet (`wallet_requestExecutionPermissions`, MetaMask 13.23+), then `veya_permission_confirm` with the wallet's `response`. Other wallets: `mode: "allowance"` with `totalCap`; the wallet sends the one approve transaction, then `veya_permission_confirm` with its `txHash`.
4. `veya_permission_spend` with `target` and `amount` (wei). A refusal (`OVER_CAP`, `TARGET_NOT_ALLOWED`, `PAUSED`, `REVOKED`, `EXPIRED`) sends nothing and still makes a receipt. Report the code and stop. Do not retry with a smaller amount unless the user asks.
5. Priced tasks: `veya_task_quote` (exact price first), the user's wallet signs `approvalMessage`, `veya_task_approve` (optionally with `grantId`), then `veya_task_run`, or `veya_task_cancel`.
6. Stop: `veya_permission_revoke` gives the wallet transaction, then `veya_permission_confirm_revoke`. To stop everything: `veya_emergency_stop`, the wallet sends the one batch transaction, then `veya_revoke_confirm_many`.
7. Receipts: `veya_activity_receipts`. Only call a receipt "on chain" when `evidence` is `"on_chain"` and it has an explorer link. Otherwise say "recorded by VEYA".

## Progress numbers

`veya_progress_stats` (no key, optional `network`: `mainnet` or `testnet`) returns `GET /v1/stats` with `schema: "veya.stats.v1"`. Every figure is `{ value, source, network, asOf }`.

- Quote a number together with its source, network and time.
- Never add mainnet and testnet together. Zero means zero.
- `recorded_by_veya` is VEYA's database, not chain proof.
- Dev/test rows are left out and counted under `notCounted`.

`/v1/stats` is public on `api.veyanet.tech` from 1.3.0. If an older server answers 401, use `veya_public_stats` (`/public/stats`) and say which one you used.

## Tools

| Tool | Arguments | What it does |
|---|---|---|
| `veya_progress_stats` | `network` | Veya's public progress numbers (GET /v1/stats): agents, wallet permissions granted/active/revoked, receipts by kind and evidence, actions allowed vs blocked, approvals, payments and ETH volume under permissions, unique wallets, API/SDK/MCP calls, plus a 30-day daily series. |
| `veya_permissions_config` | `apiKey`, `sessionToken` | Wallet permissions on this server: network (Robinhood Chain or its testnet), MetaMask Delegation Framework contracts, Veya's spending key address, and whether permissions are enabled. |
| `veya_permissions_account` | `apiKey`, `sessionToken` | Is the signed-in wallet a smart account (EIP-7702) Veya can use for permissions? |
| `veya_wallet_upgrade_confirm` | `apiKey`, `sessionToken`, `txHash` | After the user's wallet itself sent the EIP-7702 smart-account upgrade, record it. |
| `veya_permissions_list` | `apiKey`, `sessionToken` | List the wallet's spending permissions: agent, limit per period, payees, end date, uses and status (active, paused in Veya, revoking, revoked, expired). |
| `veya_permission_get` | `apiKey`, `sessionToken`, `grantId` | One permission with its on-chain status (read from Robinhood Chain), spends and receipts. |
| `veya_permission_request` | `apiKey`, `sessionToken`, `mode`, `agentId`, `label`, `periodAmountWei`, `periodSec`, `totalCap`, `targets`, `expiresAt`, `maxUses`, `supportedRuleTypes` | Step 1 of giving an agent a spending permission: returns the MetaMask permission request (default) or one capped token approve transaction (`mode: "allowance"`). |
| `veya_permission_confirm` | `apiKey`, `sessionToken`, `grantId`, `response`, `txHash` | Step 2: record the wallet's result (MetaMask `response`, or the approve `txHash`). |
| `veya_permission_spend` | `apiKey`, `sessionToken`, `grantId`, `target`, `amountWei`, `callData`, `idempotencyKey` | Pay an allowed payee from the user's wallet under a permission. |
| `veya_permission_pause` | `apiKey`, `sessionToken`, `grantId` | Pause a permission in Veya right away (reversible). |
| `veya_permission_resume` | `apiKey`, `sessionToken`, `grantId` | Resume a paused permission (only if it is still live on chain). |
| `veya_permission_revoke` | `apiKey`, `sessionToken`, `grantId` | Stop a permission in Veya now and return the revoke transaction the user's wallet must send. |
| `veya_permission_confirm_revoke` | `apiKey`, `sessionToken`, `grantId`, `txHash` | Check Robinhood Chain for the revoke. |
| `veya_emergency_stop` | `apiKey`, `sessionToken`, `agentId` | Stop everything (or one agent with agentId): pauses every permission in Veya at once, declines pending task approvals, and returns ONE revoke transaction for the user's wallet (txKind batch). |
| `veya_revoke_confirm_many` | `apiKey`, `sessionToken`, `grantIds`, `txHash` | Confirm on Robinhood Chain that several permissions are revoked (after an emergency stop transaction). |
| `veya_tasks_config` | `apiKey`, `sessionToken` | Task executor settings: providers, funding mode (wallet permission or deposit ledger), test mode, quote lifetime and fees. |
| `veya_tasks_list` | `apiKey`, `sessionToken`, `limit` | Recent tasks with status and amounts. |
| `veya_task_quote` | `apiKey`, `sessionToken`, `question`, `maxSpendWei` | Get an exact price for a research task before anything is spent. |
| `veya_task_get` | `apiKey`, `sessionToken`, `taskId` | One task: status, amounts, receipts, and approvalMessage while it waits for approval. |
| `veya_task_approve` | `apiKey`, `sessionToken`, `taskId`, `signature`, `grantId` | Approve a quoted task with the user's wallet signature over its approvalMessage. |
| `veya_task_run` | `apiKey`, `sessionToken`, `taskId`, `idempotencyKey` | Run an approved task. |
| `veya_task_cancel` | `apiKey`, `sessionToken`, `taskId` | Cancel a quoted or approved task that has not run; any reserved amount is released. |
| `veya_activity_receipts` | `apiKey`, `sessionToken`, `limit`, `before`, `kind` | The wallet's receipts timeline, newest first: payments, refusals, permission changes and tasks. |

Arguments in the table are top-level schema keys. `apiKey` or `sessionToken` authenticates. Full replies are in the MCP repo's `docs/TOOLS.md`.
