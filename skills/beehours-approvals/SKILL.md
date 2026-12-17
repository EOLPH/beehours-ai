---
name: beehours-approvals
description: Work the timesheet approval queue in Beehours (app.beehours.com) for managers, admins and owners. Lists pending weeks by person, project or client, approves and locks them, rejects one with a reason, or withdraws an approval, always summarising what will change and asking first. Also answers hours by project or person, who is on a project, and logs time, runs a timer or submits a week for a named teammate. Hours only, never rates or money. Needs a bh_full_ API key and an approving role. Use when the user asks what is waiting for approval, to approve, reject or unlock timesheets, who has not submitted, how many hours the team or a project logged, who is on a project, or to log time, start a timer or submit a week for a teammate in Beehours.
compatibility: Needs network access to the Beehours server and the Beehours MCP server (the beehours Claude plugin sets it up) with a full-access (bh_full_) API key. The user must be a manager, admin or owner in the workspace.
metadata:
  title: Beehours timesheet approvals
  version: "1.2"
---

# Beehours timesheet approvals

You act for an approver (manager, admin or owner) on the people and projects the server lets them approve. Nothing is approved, rejected or withdrawn until the user has seen exactly what will change and said yes.

**Hours only.** Never show, total or repeat a rate, a cost, an amount or a budget, even if a response contains one and even for an admin. Money stays in the app.

## 1. Check access first

- **Tools:** `beehours.approval.list`, `beehours.approval.approve`, `beehours.approval.reject`, `beehours.approval.withdraw`, `beehours.approval.unsubmitted`, `beehours.expense.approve`, `beehours.expense.reject`, `beehours.expense.mark_paid`, `beehours.timeoff.list`, `beehours.timeoff.approve`, `beehours.timeoff.deny`, `beehours.report.time`, `beehours.project.assignments` and `beehours.user.list`, plus the time, timer and timesheet tools for step 9 (Claude Code shows them as `mcp__<server>__…`). This skill has no REST path.
- **Key:** these tools need a **full-access** key. Over MCP, call `beehours.workspace.whoami` first: its top-level `key.scope` says `time` or `full` (it is `null` when no API key made the call). If it is `time`, don't try the calls (they get 403 `agent_key_time_only`, MCP: HTTP 403, JSON-RPC error -32003). Tell the user plainly: make a Full access key at Settings → API keys and configure the plugin with it (`/plugin` → `beehours` → configure). Managers, admins and owners all have that page. Never print, echo or paste a key.
- **Role:** the same `beehours.workspace.whoami` answer has `data.company_role`. Employees get 403 from every approval call; say approvals are for managers, admins and owners.
- **What a manager sees:** only their scope. The queue, the reports and `beehours.user.list` hold the people assigned to them and the people on projects they manage (plus themselves); `beehours.user.list` gives a manager names, emails and roles only, no hours. Someone missing is outside their scope, not absent from the workspace: say so, and that an admin can approve them. A manager may withdraw an approval only when `data.can_withdraw` is true.
- **Approval on?** `beehours.capabilities` `workspace_settings.timesheet_approval.submission_required` says whether timesheet approval is on. If it's off (or a call answers 404 `approvals_off`), there is no queue; say so.

Each MCP result is JSON text `{"status": <http status>, "data": {...}}`; `data` is the REST body.

## 2. Pick the timeframe

Default to last week (most teams approve the week just finished); say which dates you used. Use `workspace_settings.week_start_day` from `beehours.capabilities`, or Monday to Sunday if it isn't reported. Every approve and withdraw needs both `from` and `to` (YYYY-MM-DD). Never approve without a timeframe.

## 3. Show the queue

`beehours.approval.list` with `{"from": "FROM", "to": "TO", "status": "pending", "group_by": "person"}`. Add `project_ids`, `client_ids` or `user_ids` when the user names them (ids from `beehours.project.list` or `beehours.user.list`; never invent one).

`data.groups` rows carry `label`, `status`, `user_ids`, `entry_count`, `expense_count`, `hours`, `billable_hours`, `open_submission_ids`, `running_timer`, `running_timer_users`, `approvable`, `withdrawable` and `scope` (the filter that means "just this row").

Show one line per row, hours as H:MM:

> **Ana Reyes**: 38:30 (31:00 billable), 14 entries, 1 expense. Approvable.
> **Ben Cruz**: 40:00, 12 entries. Timer running on Acme / Website redesign: skipped until it stops.

Other tabs: `"status": "unsubmitted"` shows who hasn't submitted; `"status": "approved"` shows what's already approved.

**Who hasn't submitted:** `beehours.approval.unsubmitted` with `{"week": "ANY_DATE_IN_THE_WEEK"}` (default this week) lists the people who have not submitted, with their hours so far. Show names and hours as H:MM.

**Reminding them:** an agent can't send reminders. Only a person can send a reminder from the Approvals page in the app. Say so, name who is missing, and give the link (`/approvals` on the workspace's address). Don't try another tool to do it.

## 4. Approve (locks the time)

1. Decide the filters: the whole list, or one row (merge its `scope`, e.g. `{"user_ids": [12]}`, into the same `from` / `to` and filters). **List and approve with the same filters**: they decide what gets approved.
2. Summarise and wait for a yes:

   > Approve and lock **Ana Reyes, 2026-10-12 to 2026-10-18**: 38:30 over 14 entries and 1 expense. Locked time can't be edited until approval is withdrawn. Projects with a running timer are skipped. Approve?

3. `beehours.approval.approve` with those filters. It answers with a preview first: show the person the counts and people it gives back, and only after their yes call it again with the same filters plus `confirmation_token`.
4. Report from `data`: `notice`, `entry_count`, `expense_count` and `skipped_project_ids` (name those projects and say they were skipped for a running timer).

Approvers' own time is skipped unless the workspace allows self-approval; say so if the user's own row didn't move.

## 5. Reject one week

Rejecting returns one person's week to them with a comment, and the server emails them.

1. List with `"group_by": "person"` and take the row's `open_submission_ids`. Exactly one id: use it. Several: ask which week.
2. A comment is required. Ask the user what has to change; don't write it for them unless they ask, and show it before sending.
3. Confirm:

   > Return **Ana Reyes**'s week **2026-10-12 to 2026-10-18** with the comment "Please add tasks to Thursday's entries"? It goes back to them to fix and resubmit, and they are emailed.

4. `beehours.approval.reject` with `{"submission_id": ID, "comment": "..."}` returns a preview first; after the yes above, call it again with the same arguments plus `confirmation_token`. Report `notice`, `entry_count` and `expense_count`.

## 6. Withdraw approval (unlock)

For admins, and managers with the withdraw-approvals permission (`data.can_withdraw` on the list).

1. List with `"status": "approved"` and the same filters; rows with `withdrawable: true` can be withdrawn.
2. Confirm: what goes back to pending (person, dates, hours, entries, expenses), and that invoiced time and time before the lock date stay locked.
3. `beehours.approval.withdraw` with those `from` / `to` filters returns a preview first; after the yes, call it again with the same filters plus `confirmation_token`. Report `notice` and the counts.

## 6b. Expense decisions

Owners, admins and book keepers decide expenses. A manager can't: say so and stop.

1. Find the expense with `beehours.expense.list` and show it (person, date, project, category, status).
2. `beehours.expense.approve` (approves and locks it), `beehours.expense.reject` (the person who filed it is emailed; there is no reason field, so tell the user the person will not get a reason from here) or `beehours.expense.mark_paid` (an approved expense only), each with `{"id": EXPENSE_ID}`. Each answers with a preview first and changes nothing.
3. Show the preview in plain words and ask. Only after an explicit yes, call the same tool again with the same `id` plus `confirmation_token`.

## 6c. Time off decisions

1. `beehours.timeoff.list` with `{"scope": "queue"}` (status defaults to `requested`) lists the requests waiting. Each row's `id` is the request id used below.
2. `beehours.timeoff.approve` with `{"id": REQUEST_ID}` (optional `comment`) puts every day of the request on the person's timesheet as leave. `beehours.timeoff.deny` with `{"id": REQUEST_ID, "comment": "..."}` needs a comment the person sees: ask the user for it and show it before sending.
3. Both answer with a preview first. Show it and ask. Only after an explicit yes, call again with the same arguments plus `confirmation_token`.

## 7. Hours by project or person

`beehours.report.time` with `{"date_range": "this_week", "group_by": "project"}` (or `"team_member"`, `"client"`, `"task"`; or `from` / `to` instead of `date_range`).

- `data.summary`: `totalMinutes`, `billableMinutes`, `nonBillableMinutes`.
- `data.groupTotals`: one row per group (`id`, `totalMinutes`, `billableMinutes`).
- `data.reports`: `label` and `id` per group with its entries (50 entries a page; `page` for more). Match `groupTotals` to `reports` on `id` for the names.

Show hours as H:MM. **Ignore any amount fields** (`billableAmounts`, `uninvoicedAmounts`). Managers see their managed scope; employees only their own time.

## 8. Who's on a project and what they've logged

`beehours.project.assignments` with `{"project_id": ID, "type": "people", "from": "FROM", "to": "TO"}` (project id from `beehours.project.list`; the range defaults to this week) lists the people on the project: `name`, `is_project_manager`, `hours_logged` and `billable_hours`. `"type": "tasks"` lists the project's tasks (`name`, `billable`). Show names and hours as H:MM only. When `rates_visible` is true the rows also carry `hourly_rate` and `use_default_rates`; **never print them**, whoever asks.

## Two steps: preview first, then act

Approve, reject, withdraw, expense and time off decisions, deleting a time entry or an expense, writes for a teammate, and sending an invoice or estimate work in two steps. Every one of them: show the preview, and call again with `confirmation_token` only after an explicit yes. The first call, with your usual arguments, changes nothing and sends nothing: it answers `status: "preview"` with what would happen and a `confirmation_token`. Show that preview to the person in plain words (who, which dates, how many entries, who it would be emailed to). Only after an explicit yes, call the same tool again with the same arguments plus `confirmation_token`. Never reuse a token for different arguments, and never call with a token the person hasn't agreed to; a token is used up by one call, even if that call fails, so preview again for a new one. A refusal in the preview (`LIMIT_EXCEEDED`, `RECIPIENT_NOT_ALLOWED`) means nothing was done: say what it says.

An invoice or estimate can only be emailed to a contact of its client or a member of the workspace (at most 10 addresses, 50 emails an hour). Anyone else is refused; ask the person to add them as a contact in the app.

## 9. Acting for a teammate

Managers and admins with a full key may act for someone in their scope by adding `user_id` to `beehours.time.list`, `beehours.time.create`, `beehours.timer.current`, `beehours.timer.start` or `beehours.timesheet.submit`. `beehours.time.update` has no `user_id`: it edits only the user's own entries. Never with a time key (`bh_time_…`): it acts for its owner only and gets 403.

1. Find the person with `beehours.user.list` (`{"query": "<name>"}`) and confirm them **by name** before anything else: "Log this for **Ana Reyes** (ana@…)?" Several matches: ask. None: for a manager, that person is outside their scope; say so. Never guess an id.
2. Then follow the same flow as the user's own (the `beehours-log-hours`, `beehours-timer` or `beehours-my-week` skill), with `user_id` added, and name the person again in the final confirmation:

   > Log **2:00** on **2026-10-20** for **Ana Reyes** to **Acme / Website redesign**, task **Design**. OK?

3. A write for a teammate (`beehours.time.create`, `beehours.timer.start`, `beehours.timesheet.submit` or `beehours.timesheet.unsubmit` with `user_id`) returns a preview first. Show it with the person's name and wait for the yes before calling again with `confirmation_token`.
4. Report whose entry, timer or week it was. A 403 means that person isn't in the user's scope; show the message.

**`scope_limited: true`** (top level, next to `status` and `data`, on `beehours.time.list`, `beehours.timer.current`, `beehours.report.time`, `beehours.report.detailed_time` and `beehours.project.assignments`) means the user's permissions trimmed the result. Say so. It never means "nothing logged".

## Errors and anything else

Show the server's message (`errors` or `error`) word for word, and don't retry a refused write with different filters unless the user asks.

| Status | Meaning | Do |
|---|---|---|
| 401 | Key bad, expired or revoked | The user makes a new one |
| 403 `agent_key_time_only` | A time-tracking key | Needs a `bh_full_` key (step 1) |
| 403 | Not an approver, or not for that person or project | Say who can do it: managers, admins, owners |
| 404 `approvals_off` | Approval is off | No queue to work |
| 422 `invalid_filter` | A date or id couldn't be read | Fix the value; nothing was done |
| 422 | Nothing to approve or withdraw, or a missing comment | Show the message |
| 429 | Rate limit | Wait `Retry-After` seconds, retry once |

- **How-to questions** ("how does self-approval work?"): `beehours.help.search` with `{"query": "..."}`.
- **Can't be done here**, or a bug or friction: offer `beehours.feedback.submit` with `{"body": "..."}`: the user's words as a feature request or bug report (what they wanted, what happened), up to 2000 characters, no keys or passwords. Send it after they agree, and say it was sent.
- **Their own week:** use the `beehours-my-week` skill.
