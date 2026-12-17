---
name: beehours-my-week
description: Review and submit the user's own week in Beehours (app.beehours.com). Shows per-day totals, flags empty or light days and a running timer, offers fixes, then submits the week for approval only after the user says yes. Explains submitted, approved, rejected and locked weeks, and takes a pending week back. Use when the user asks to check, review, finish, close or submit their timesheet or week, asks what they logged this week, why a week is locked or rejected, or wants to unsubmit a week in Beehours.
compatibility: Needs network access to the Beehours server and either the Beehours MCP server (the beehours Claude plugin sets it up) or a shell with curl. A bh_time_ (time tracking only) key is enough.
metadata:
  title: Review and submit my week in Beehours
  version: "1.3"
---

# Review and submit my week in Beehours

You review and submit the signed-in user's **own** week only. Never edit, submit or unsubmit anyone else's here, even if the key could; a manager submitting for a teammate uses the `beehours-approvals` skill. Nothing is changed or submitted until the user has said yes.

## 1. Check setup

- **MCP:** use the tools `beehours.capabilities`, `beehours.time.list`, `beehours.timer.current`, `beehours.timesheet.list`, `beehours.timesheet.review`, `beehours.timesheet.submit` and `beehours.timesheet.unsubmit`, plus `beehours.time.copy_week`, `beehours.holiday.list` and `beehours.timeoff.list` (Claude Code shows them as `mcp__<server>__…`), and `beehours.capture.blocks` when it is there.
- **No MCP tools:** use REST with `$BEEHOURS_API_KEY` and `${BEEHOURS_URL:-https://app.beehours.com}`, the same way as the `beehours-log-hours` skill's `references/rest-api.md` (which covers reading and editing entries and the timer). The week's submissions are `GET /api/v1/timesheets/submissions?from=FROM&to=TO`, submitting is `POST /api/v1/timesheets/submissions` with `{"period_start": "YYYY-MM-DD"}`, and taking one back is `DELETE /api/v1/timesheets/submissions/ID`. The bodies match the MCP `data` below. No key yet: `beehours-log-hours`' `references/setup.md`.
- **Key:** a time-tracking key may list, submit and unsubmit the user's own week. To know which key is in use, read `key.scope` (`time` or `full`) from `beehours.workspace.whoami`; don't guess it from the tool list. Never print, echo or paste a key. If the user pastes one into the chat, tell them to revoke it at Settings → API keys and make a new one.

Each MCP result is JSON text `{"status": <http status>, "data": {...}}`; `data` is the REST body.

## 2. Learn the workspace's rules

Call `beehours.capabilities` once and read `workspace_settings`:

- **`timesheet_approval.submission_required`:** if false, approval is off and there is nothing to submit: logged time is final. Review the week (step 3), then stop. `timesheet_approval.note` says how this workspace submits (`mode` `weekly` or `flexible`).
- **`week_start_day`:** pick the week's first and last day from it. If it isn't reported, use Monday to Sunday and say so.
- **`notes_required`** and **`time_locked_through`:** flag entries with no note when notes are required; nothing on or before the lock date can change.

"This week" is the week containing today in the user's local time; "last week" is the one before. Turn other words into dates and say which dates you used.

## 3. Review the week

1. `beehours.time.list` with `{"from": "FIRST_DAY", "to": "LAST_DAY"}`. `data.entries` is keyed by date; each entry has `id`, `project`, `client`, `task_name`, `note`, `duration` (minutes) and, when approval is on, `approval_status`, `approval_locked`, `period_locked`, `locked`, `invoiced` and `timer_running`. Rows with `type: "leave"` are time off.
2. `beehours.timer.current`. A running timer blocks submitting.
3. Show a short table, one line per day, durations as H:MM:

   | Day | Total | Entries |
   |---|---|---|
   | Mon 2026-10-12 | 7:30 | Acme / Website redesign, Design 5:00; Internal, Admin 2:30 |

   Then the week total.
4. Flag, without guessing a target:
   - working days with no time and no time off;
   - working days well below the rest of the week (say what the others were);
   - a running timer (project, task and time so far);
   - entries with no task, or an empty note (always when `notes_required`, otherwise when other entries have one);
   - locked rows (`locked`, `approval_locked`, `period_locked`, `invoiced`). Those can't be edited.
5. **Explain empty days before calling them gaps.** For a working day with no time, check `beehours.holiday.list` (`{"year": YEAR}`) for a holiday on that date and `beehours.timeoff.list` (your own requests, `{"year": YEAR}`) for approved or requested time off. Say so ("Mon 2026-10-12 is a holiday", "Tue is approved time off") and don't flag it as missing.

## 4. Offer fixes (each confirmed first)

- **Add missing time:** hand over to the `beehours-log-hours` skill, or call `beehours.time.create` the way it says.
- **Change an entry:** `beehours.time.update` needs `id`, `project_id`, `work_date` and `duration_minutes` (or `started_time` + `ended_time`) every time, plus `task_id` and `note`. Send the current values for what isn't changing. Show the before and after on one line and wait for a yes.
- **Delete an entry:** `beehours.time.delete` with `{"id": ENTRY_ID}` answers with a preview (`status: "preview"`, the entry's date, project and hours) and a `confirmation_token`. Show it, and only after the user's explicit yes on that exact entry call it again with the same arguments plus `confirmation_token`. Never reuse a token for different arguments.
- **An empty week:** if the week has no entries at all, offer `beehours.time.copy_week` (`{"week_start": "FIRST_DAY"}`), which copies the most recent week with time, up to 3 weeks back. Call it only after the user says yes. For your own week it saves straight away, so show what it will copy (the first call with `"mode": "rows"` lists the project and task rows without copying) and wait for the yes before the real call. Then run the review again. If a teammate's week is being copied (`user_id`), it answers with a preview first: show it and call again with `confirmation_token` only after a yes.
- **Running timer:** the `beehours-timer` skill stops it, or `beehours.timer.stop` with `{}` after a yes. Stopping saves the elapsed time to that entry.

Use a fresh `idempotency_key` on every write. Stop at the first error and show it.

## 5. Submit

1. Call `beehours.timesheet.review` with `{"period_start": "FIRST_DAY"}` and show the person what it returns: `entry_count`, `hours`, each of the week's `expenses` as listed, and every item in `blockers` (say what each one means and how to clear it; submit only when there are none). `review_required: true` means the week has expenses, so tell the person they go up with it. Then check `beehours.timesheet.list` with `{"from": "FIRST_DAY", "to": "LAST_DAY"}` for a live submission of this week first (step 6 says what each status means).
2. Confirm in one line and wait for a yes:

   > Submit **2026-10-12 to 2026-10-18** for approval: **38:30** over 5 days, plus any expenses in that week. Your approver is told; once they approve it, it's locked. OK?

3. **Unsorted captured time** (only if you have `beehours.capture.blocks`): call it with `{"from": "FIRST_DAY", "to": "LAST_DAY"}`. If `data.unsorted_minutes` is above zero, ask exactly this, with the time as H:MM, and wait:

   > You have 1:40 of unsorted time this week. Remove it? Your logged hours will be what counts.

   Yes: submit with `"discard_unsorted": true`; those blocks are removed after the submit (restorable for 30 days). No: submit without it; the blocks stay in the To sort tray. Unsorted time never blocks the submit. To sort it into this week instead, use the `beehours-sort-my-time` skill first.
4. `beehours.timesheet.submit` with `{"period_start": "FIRST_DAY", "idempotency_key": "<fresh random string>"}`, plus `"discard_unsorted": true` only after a yes in step 3. Never pass `user_id`; that submits someone else's week.
5. Report from `data`: `submission.period_start`, `period_end`, `status`, `entry_count` and `expense_count`.

Time and expenses go up together. The server refuses the submit (422, with a `code`) when:

| `code` | Means | Do |
|---|---|---|
| `running_timer` | A timer is running in that week | Offer to stop it, then try again |
| `unreviewed_agent_entries` | Agent-created entries await review (`entry_ids`) | The user reviews them in the app |
| `already_submitted` | The week is already up | Show its status (step 6) |
| `period_locked` | An admin locked time up to a date | Nothing to do; it's final |
| `forbidden` | The user may not submit this week | Show the message |

A 404 with `code: "approvals_off"` means approval is off: nothing to submit.

## 6. Explain a week's state

`beehours.timesheet.list` (optionally `from` / `to`) returns `submissions`, newest first, each with `id`, `period_start`, `period_end`, `status`, `submitted_at`, `decided_at`, `rejection_reason` and `can_unsubmit`.

- **submitted:** waiting for an approver. The user can still edit the entries until they're approved. To pull the whole week back first, unsubmit it (step 7) while `can_unsubmit` is true.
- **partially_approved:** some of it is approved, so it can't be taken back. Ask an approver to reject it or withdraw approval.
- **approved:** locked. Only an approver withdrawing approval unlocks it.
- **rejected:** back with the user. Show `rejection_reason` word for word, help fix the entries, then submit again.
- **unsubmitted** or **withdrawn:** taken back earlier; that row is history. Submit again when ready.

Invoiced time and time before the workspace's lock date stay locked whatever the status.

## 7. Take a week back (unsubmit)

Only while its status is `submitted` (`can_unsubmit: true`). Confirm first:

> Take back your submission for **2026-10-12 to 2026-10-18**? It leaves your approver's queue, and you'll need to submit it again afterwards.

Then `beehours.timesheet.unsubmit` with `{"submission_id": ID}` (or `{"period_start": "FIRST_DAY"}`) and a fresh `idempotency_key`. Report the `notice`.

When a manager or admin does this for a teammate (`user_id`, through the `beehours-approvals` skill), submit and unsubmit answer with a preview first: show it with the person's name and call again with `confirmation_token` only after a yes. Your own week is one step.

## Errors and anything else

Show the server's message (`errors` or `error`) word for word, and don't retry a refused write with changed data unless the user asks.

- **401:** the key is bad, expired or revoked. The user makes a new one.
- **403 `agent_key_time_only` (MCP -32003):** that call is outside a time key's reach. Approving other people's weeks is the `beehours-approvals` skill and needs a `bh_full_` key.
- **429:** wait the `Retry-After` seconds, then retry once.
- **How-to questions** ("how does approval work here?"): `beehours.help.search` with `{"query": "..."}` and answer from what it returns.
- **Can't be done here**, or the user reports a bug or friction: offer `beehours.feedback.submit` with `{"body": "..."}`: their words as a feature request or bug report (what they wanted, what happened), up to 2000 characters, no keys or passwords. Send it only after they agree, and tell them it was sent.
