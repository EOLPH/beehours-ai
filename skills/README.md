# Beehours agent skills

Seven [Agent Skills](https://agentskills.io/specification) (the format `npx skills` and skills.sh use) that let Claude work in Beehours for the person using it:

| Skill | Does |
|---|---|
| `beehours-log-hours` | Finds the project and task, confirms date, duration and note, and creates the time entry. Setup, REST and MCP details are in its `references/` |
| `beehours-timer` | Checks, starts and stops the person's one running timer, and warns before replacing a running one |
| `beehours-my-week` | Reviews the person's week (per-day totals, empty or light days, a running timer), offers fixes, submits it for approval after a yes, reads the week's review (blockers, expenses) before submitting, offers to copy the last week into an empty one, explains empty days from holidays and time off, explains submitted, approved and rejected weeks, and unsubmits to edit. A time key is enough |
| `beehours-expenses` | Logs, lists, shows and edits the person's own expenses (project, category, units or amount, date, billable, notes), confirming first, and deletes one of their own after a preview. No receipt upload. MCP only; needs a `bh_full_` key |
| `beehours-approvals` | For managers, admins and owners: the approval queue, who has not submitted, approve, reject with a comment, withdraw, expense decisions (approve, reject, mark paid), time off decisions (approve, deny), hours by project or person, who is on a project, and logging time, the timer or submitting a week for a named teammate. Hours only, never money. MCP only; needs a `bh_full_` key |
| `beehours-sort-my-time` | Sorts the person's captured Claude Code time (the To sort tray) into entries: lists blocks by day, suggests a split across their own projects and tasks, saves after a yes; removes and restores blocks; turns capture on, off, paused or resumed. MCP only; a time key is enough |
| `beehours-log-my-day` | Logs a whole day from one plain-words message: splits it across the person's own projects and tasks, shows a table, creates the entries after a yes. For the Claude desktop app as much as Claude Code. MCP only; a time key is enough |

**Install as a Claude plugin:** `/plugin marketplace add EOLPH/beehours-ai`, then `/plugin install beehours@beehours`. Without the repo, download the skills in the app: **Settings -> Agent & API docs -> Use Beehours with Claude** (`/settings/agent-docs#claude-setup`), which has the full step-by-step guide and a **Download Claude skills (.zip)** button. To install from a local checkout, follow the steps below.

## Install

1. Each user mints a **Time tracking only** API key at https://app.beehours.com/settings/api-keys. It covers log-hours, timer, my-week, sort-my-time and log-my-day; expenses and approvals need a **Full access** key.
2. Store it in the `BEEHOURS_API_KEY` environment variable. See `beehours-log-hours/references/setup.md`.

From the repo root, with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add ./skills -a claude-code        # this project only (.claude/skills/)
npx skills add ./skills -a claude-code -g     # every project (~/.claude/skills/)
```

Or copy the folders by hand:

```bash
mkdir -p ~/.claude/skills
cp -R skills/beehours-* ~/.claude/skills/
```

Restart Claude Code, then ask "log 1h30 on <project> for today", "start my timer on <project>" or "check my week and submit it".
