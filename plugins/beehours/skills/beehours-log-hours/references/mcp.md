# Beehours over MCP

- **Server:** `<base>/mcp`, streamable HTTP, JSON-RPC over POST, stateless (no session id). `<base>` is https://app.beehours.com.
- **Auth:** `Authorization: Bearer <key>`.
- **Headers:** send `Content-Type: application/json` and `Accept: application/json, text/event-stream`.

## Tools a time-only key can call

A time-only key's `tools/list` contains exactly these 35 tools. A call to any other tool is refused with HTTP 403 and JSON-RPC error `-32003`, `data.error: "agent_key_time_only"`.

| Tool | Arguments | Does |
|---|---|---|
| `beehours.workspace.whoami` | none | Who am I, which workspace, and the key: top-level `key` is `{scope: "time"\|"full", name, expires_at}` (`expires_at` null when it never expires) |
| `beehours.project.list` | `search?` | Projects visible to me (same rows as REST `GET /api/v1/projects`) |
| `beehours.task.list` | `project_id?`, `include_archived?` | With `project_id`, the project's task assignments (use `task_id`) |
| `beehours.task.types` | none | The workspace's task types (`id`, `name`): the names `task_type` takes. Empty when the workspace uses none |
| `beehours.time.list` | `from`, `to` (YYYY-MM-DD) | My entries in a date range |
| `beehours.time.create` | `project_id`, `work_date` and either `duration_minutes` or `started_time` + `ended_time` (required); `task_id`, `task_type`, `note`, `source_metadata`, `dry_run`, `idempotency_key` | Create an entry |
| `beehours.time.update` | `id`, `project_id`, `work_date` and either `duration_minutes` or `started_time` + `ended_time` (required); `task_id`, `task_type` (omit to keep it, `""` to clear it), `note`, `source_metadata`, `dry_run`, `idempotency_key` | Edit my entry |
| `beehours.time.delete` | `id`; `dry_run`, `idempotency_key` | Delete my entry |
| `beehours.timer.current` | none | My running timer, or `running: false` |
| `beehours.timer.start` | `project_id` (or `timesheet_entry_id`), `task_id`, `note`, `work_date`, `dry_run`, `idempotency_key` | Start my timer (stops any other) |
| `beehours.timer.stop` | `dry_run`, `idempotency_key` | Stop my timer |
| `beehours.timesheet.list` | `from?`, `to?` | My timesheet submissions (weeks sent for approval), newest first |
| `beehours.timesheet.submit` | `period_start?`, `discard_unsorted?`; `dry_run`, `idempotency_key` | Submit my week for approval (`discard_unsorted: true` removes my unsorted captured time in it, only after the user says yes) |
| `beehours.timesheet.unsubmit` | `submission_id` or `period_start`; `dry_run`, `idempotency_key` | Take back my pending week |
| `beehours.capture.settings` | none to read; `enabled?`, `paused?`, `idle_minutes?` (5 to 60), `ignored_folders?` to change | My Claude Code time capture: on or off (off by default), paused, idle limit, ignored folders, time zone, unsorted totals |
| `beehours.capture.blocks` | `from?`, `to?` (YYYY-MM-DD, up to 62 days), `status?` (`unsorted` or `removed`) | My captured time (the To sort tray) by day, with time already logged each day |
| `beehours.capture.sort` | `block_ids`, `rows` (`project_id`, `task_id?`, `task_type?`, `minutes`, `note?`); `dry_run`, `idempotency_key` | Turn one day's blocks into entries (the `beehours-sort-my-time` skill) |
| `beehours.capture.remove` | `block_ids`; `dry_run`, `idempotency_key` | Remove blocks from my tray (restorable 30 days) |
| `beehours.capture.restore` | `block_ids`; `dry_run`, `idempotency_key` | Put removed blocks back |
| `beehours.help.search` | `query`; `top_k?` | Search the in-app help (never reads account data) |
| `beehours.feedback.submit` | `body` (up to 2000 characters); `dry_run`, `idempotency_key` | Send feedback to the Beehours team |
| `beehours.time.copy_week` | `week_start`; `mode?` (`entries` or `rows`), `user_id?`, `confirmation_token?` | Copy the most recent week with time (up to 3 weeks back) into this week. Mine: one step. A teammate's: preview first |
| `beehours.time.bulk_update` | `ids`, `project_id`; `task_id?`, `confirmation_token?` | Move my entries to another project and task. Preview first |
| `beehours.time.bulk_delete` | `ids`; `confirmation_token?` | Delete my entries. Preview first |
| `beehours.timesheet.review` | `period_start?`, `period_end?` | Check my week before submitting: entries, hours, expenses and anything that blocks the submit |
| `beehours.timeoff.balances` | `year?` | My time off balances |
| `beehours.timeoff.list` | `year?`, `status?` | My time off requests |
| `beehours.timeoff.preview` | `start_date`; `end_date?` and the other request fields | What a time off request would do, without making it |
| `beehours.timeoff.request` | `start_date`; `end_date?` and the other request fields | Request time off |
| `beehours.timeoff.cancel` | `id` (the request id) | Cancel my time off request. Preview first |
| `beehours.holiday.list` | `year?` | The workspace's holidays |
| `beehours.notification.list` | `limit?`, `before_id?` | My notifications |
| `beehours.notification.read` | `id` | Mark one of my notifications read |
| `beehours.notification.read_all` | none | Mark all my notifications read |
| `beehours.capabilities` | none | The tool catalog and the workspace's settings |

How results come back:

- **Tool results:** `result.content[0].text` is JSON `{"status": <inner HTTP status>, "data": <the REST body>}`. When the inner status isn't 2xx, `result.isError` is `true` and the outer HTTP status is still 200. Show `data.errors` or `data.error` to the user.
- **`dry_run: true`:** returns the request that would be sent and writes nothing.
- **`idempotency_key`:** returns the first result again for 24 hours. Use a fresh one per entry, so a retried call can't log the time twice.
- **Labels:** every MCP write is labelled `source: "mcp"`. `source_metadata` keeps only `tool` and `skill`.

## Checking the connection by hand (curl)

These are the raw JSON-RPC calls an MCP client makes. Use them to check a key works, or when you have a shell but no MCP client. Placeholders are the same as in [rest-api.md](rest-api.md). `MCP_ID` is any string or number that identifies the request.

Initialize:

```bash beehours-request:mcp-initialize
curl -sS -w '\nHTTP %{http_code} retry-after=%header{retry-after}\n' \
  -X POST "${BEEHOURS_URL:-https://app.beehours.com}/mcp" \
  -H "Authorization: Bearer $BEEHOURS_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-03-26" \
  -H "MCP-Method: initialize" \
  --data-binary @- <<'JSON'
{"jsonrpc": "2.0", "id": "MCP_ID", "method": "initialize", "params": {"protocolVersion": "2025-03-26", "capabilities": {}, "clientInfo": {"name": "beehours-log-hours", "version": "1.0"}}}
JSON
```

The answer's `result.serverInfo.name` is `beehours_mcp_server`.

List the tools:

```bash beehours-request:mcp-tools-list
curl -sS -w '\nHTTP %{http_code} retry-after=%header{retry-after}\n' \
  -X POST "${BEEHOURS_URL:-https://app.beehours.com}/mcp" \
  -H "Authorization: Bearer $BEEHOURS_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-03-26" \
  -H "MCP-Method: tools/list" \
  --data-binary @- <<'JSON'
{"jsonrpc": "2.0", "id": "MCP_ID", "method": "tools/list", "params": {}}
JSON
```

Find the project, then its tasks:

```bash beehours-request:mcp-project-list
curl -sS -w '\nHTTP %{http_code} retry-after=%header{retry-after}\n' \
  -X POST "${BEEHOURS_URL:-https://app.beehours.com}/mcp" \
  -H "Authorization: Bearer $BEEHOURS_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-03-26" \
  -H "MCP-Method: tools/call" \
  --data-binary @- <<'JSON'
{"jsonrpc": "2.0", "id": "MCP_ID", "method": "tools/call", "params": {"name": "beehours.project.list", "arguments": {"search": "SEARCH"}}}
JSON
```

```bash beehours-request:mcp-task-list
curl -sS -w '\nHTTP %{http_code} retry-after=%header{retry-after}\n' \
  -X POST "${BEEHOURS_URL:-https://app.beehours.com}/mcp" \
  -H "Authorization: Bearer $BEEHOURS_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-03-26" \
  -H "MCP-Method: tools/call" \
  --data-binary @- <<'JSON'
{"jsonrpc": "2.0", "id": "MCP_ID", "method": "tools/call", "params": {"name": "beehours.task.list", "arguments": {"project_id": PROJECT_ID}}}
JSON
```

Log the time, only after the user has confirmed it. `IDEMPOTENCY_KEY` is a fresh random string. If the user picked a task type (from `beehours.task.types`), add `"task_type": "NAME"` to `arguments`; otherwise leave it out.

```bash beehours-request:mcp-log-time
curl -sS -w '\nHTTP %{http_code} retry-after=%header{retry-after}\n' \
  -X POST "${BEEHOURS_URL:-https://app.beehours.com}/mcp" \
  -H "Authorization: Bearer $BEEHOURS_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-03-26" \
  -H "MCP-Method: tools/call" \
  --data-binary @- <<'JSON'
{"jsonrpc": "2.0", "id": "MCP_ID", "method": "tools/call", "params": {"name": "beehours.time.create", "arguments": {"project_id": PROJECT_ID, "task_id": TASK_ID, "duration_minutes": MINUTES, "work_date": "WORK_DATE", "note": "NOTE", "source_metadata": {"tool": "claude", "skill": "beehours-log-hours"}, "idempotency_key": "IDEMPOTENCY_KEY"}}}
JSON
```

Transport-level refusals come back as a JSON-RPC `error` with a non-200 HTTP status:

| HTTP | `error.code` | Meaning |
|---|---|---|
| 401 | none | Bad, expired or revoked key |
| 403 | -32003 | A time-only key called a tool outside its list, or the workspace is suspended |
| 403 | -32001 | The request carried a browser `Origin` the server doesn't allow |
| 404 | -32004 | MCP is switched off on this server |
| 429 | none | Rate limit; wait `Retry-After` seconds |
