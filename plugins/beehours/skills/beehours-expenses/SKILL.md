---
name: beehours-expenses
description: Log, list, show and edit the user's own expenses in Beehours (app.beehours.com). Finds the project and the expense category, handles unit-priced categories such as mileage, the date, billable and notes, and confirms before it saves. Receipts can't be uploaded this way. Needs a bh_full_ API key. Use when the user asks to log, add, record, claim, check, change or fix an expense, mileage, a receipt amount or a reimbursement in Beehours.
compatibility: Needs network access to the Beehours server and the Beehours MCP server (the beehours Claude plugin sets it up) with a full-access (bh_full_) API key.
metadata:
  title: Log and edit expenses in Beehours
  version: "1.2"
---

# Log and edit expenses in Beehours

You write expenses for the signed-in user only. Nothing is saved or changed until the user has confirmed it. Edit only expenses the user filed themselves.

## 1. Check access first

- **Tools:** `beehours.expense.categories`, `beehours.expense.list`, `beehours.expense.show`, `beehours.expense.create`, `beehours.expense.update`, `beehours.expense.delete` and `beehours.project.list` (Claude Code shows them as `mcp__<server>__…`). This skill has no REST path.
- **Key:** expenses need a **full-access** key. Over MCP, call `beehours.workspace.whoami` first: its top-level `key.scope` says `time` or `full` (it is `null` when no API key made the call). If it is `time`, don't try the calls (they get 403 `agent_key_time_only`, MCP: HTTP 403, JSON-RPC error -32003). Tell the user plainly: make a Full access key at Settings → API keys and configure the plugin with it (`/plugin` → `beehours` → configure). Never print, echo or paste a key.
- **Module on?** `beehours.capabilities` `workspace_settings.modules.expenses` (or `expenses_enabled` in the `beehours.expense.categories` answer) says whether expenses are switched on in the workspace. If they're off, say so and stop.
- **Receipts:** there is no upload here. After saving, tell the user to attach the receipt to the expense in the app (Expenses).

Each MCP result is JSON text `{"status": <http status>, "data": {...}}`; `data` is the REST body.

## 2. Work out the expense

Get these from the user:

- **Project:** `beehours.expense.list` returns `data.projects`, the projects the user may file on (assigned ones; owners and admins any), each with `id`, `name`, `client_name`, `currency` and `billable_by_default`. Match the user's words on `name` and `client_name` (`beehours.project.list` with `{"search": "..."}` also matches `code`). One match: use it. Several or none: show up to 10 as `Client / Project (code)` and ask. Never invent an id.
- **Category:** `beehours.expense.categories` returns `data.expense_categories` (`id`, `name`, `unit_based`, `unit_name`, `unit_price`). Match the user's words to a `name`. Ambiguous: list the names and ask. Send `expense_category_id`; if a category has no `id`, send its name as `category_name`.
- **Amount or units:**
  - A unit-based category (`unit_based: true`, e.g. Mileage): ask for the **units** (e.g. 42 miles) and send `units`, not `amount`. The total is units × the category's price; show it as that sum.
  - Any other category: the **amount** in the project's `currency`.
- **Date:** default to today in the user's local time; turn "yesterday" or "Friday" into `YYYY-MM-DD`.
- **Billable:** leave it out to take the project's default (`billable_by_default`). Set it only when the user says billable or not billable.
- **Notes:** a short plain description (`description`). Optional `vendor_name`. Leave out card numbers and anything that doesn't belong on an expense report.

## 3. Confirm, then save

1. One line, then wait for a yes:

   > Log **42 miles** of **Mileage** (42 × 0.70 = 29.40 USD) on **2026-10-20** to **Acme / Website redesign**, billable, note "Client workshop drive". OK?

2. `beehours.expense.create` with, for example:

   ```json
   {"project_id": 123, "expense_category_id": 7, "units": 42, "date": "2026-10-20", "description": "Client workshop drive", "idempotency_key": "<a fresh random string>"}
   ```

   Add `"billable": true/false` only if the user chose. For an amount-based category send `amount` instead of `units`.
3. Report from `data.expense`: `id`, `date`, `project_name`, `category_name`, `units` and `unit_name` or `amount`, `currency`, `billable` and `status`. Remind them about the receipt.

Log several expenses one at a time, each confirmed, or confirm the whole list once and save them in order. Stop at the first error.

## 4. List and show

- **List:** `beehours.expense.list` (optional `{"query": "words"}`). `data.expenses` rows carry `id`, `date`, `category_name`, `amount`, `currency`, `description`, `project_name`, `client_name`, `billable`, `approval_status`, `locked_reason` and `submitter_name`. Managers also see their people's expenses; show and edit only the user's own unless they ask to read others.
- **One expense:** `beehours.expense.show` with `{"id": EXPENSE_ID}` for full detail.

Show a short table: date, project, category, amount (or units), billable, status.

## 5. Edit

1. `beehours.expense.show` first. If `locked_reason` is set, or `approval_status` is `approved` or `invoiced` is true, it can't be changed: say why. Otherwise the server decides; a submitted expense can usually still be edited until it is approved.
2. Show the before and after on one line and wait for a yes.
3. `beehours.expense.update` with `{"id": EXPENSE_ID, ...only the changed fields..., "idempotency_key": "..."}`. The field names are the same as for create (`amount` or `units`, `date`, `project_id`, `expense_category_id`, `billable`, `description`).
4. Report the saved values from the response.

## 5b. Delete your own expense

`beehours.expense.delete` with `{"id": EXPENSE_ID}` always answers with a preview first (`status: "preview"`, the expense's date, project and category, and a `confirmation_token`). Show it in plain words and ask. Only after an explicit yes on that exact expense, call it again with the same `id` plus `confirmation_token`. A paid expense, or one on a live invoice, is refused: say so and stop. The expense is discarded, not erased. Never reuse a token for a different expense; a token is used up by one call.

Create and edit save in one step, with your confirmation line above. If another tool in the same session answers `status: "preview"` (approvals, deleting time, sending an invoice), show the preview in plain words and call again with its `confirmation_token` only after an explicit yes.

## 6. Submitting

Expenses go for approval together with the week's time. Use the `beehours-my-week` skill to submit the week.

## Errors and anything else

Show the server's message (`errors` or `error`) word for word. Don't retry a refused write with changed data unless the user asks.

| Status | Meaning | Do |
|---|---|---|
| 401 | Key bad, expired or revoked | The user makes a new one |
| 403 `agent_key_time_only` | A time-tracking key | Needs a `bh_full_` key (step 1) |
| 403 | Not allowed, e.g. someone else's or a locked expense | Show the message |
| 404 | Expense or project not visible to the user | Re-list, then ask |
| 422 | A rule refused it: not assigned to the project, category required, units on an amount-based category, locked period | Show the message and ask what to change |
| 429 | Rate limit | Wait `Retry-After` seconds, retry once |

- **How-to questions** ("how do I attach a receipt?"): `beehours.help.search` with `{"query": "..."}`.
- **Can't be done here** (receipt upload), or a bug or friction: offer `beehours.feedback.submit` with `{"body": "..."}`: the user's words as a feature request or bug report (what they wanted, what happened), up to 2000 characters, no keys or passwords. Send it after they agree, and say it was sent.
- **Hours, not money:** for time use `beehours-log-hours`.
