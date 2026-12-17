# Beehours AI tools

Tools that let your AI assistant work in [Beehours](https://app.beehours.com): log hours, run your timer, submit your week, log expenses and (for managers) work the approval queue, from a chat.

This repo has:

- a Claude plugin, `beehours`, with seven skills and the Beehours MCP server;
- the same skills as plain [Agent Skills](https://agentskills.io/specification), for other agents;
- ready-made MCP connection files for Claude Code, Claude Desktop and Cursor.

## Make an API key

Sign in at https://app.beehours.com, open Settings, then API keys (https://app.beehours.com/settings/api-keys) and create a key. Copy it right away; it is shown once.

| Key starts with | Access |
|---|---|
| `bh_time_` | Time tracking only: your projects and tasks, your own time and timer, submitting your own week. Enough for most people. |
| `bh_full_` | Everything you can do in Beehours, at your role. Expenses and approvals need this one. |

Keep keys private. If one leaks, revoke it on the same page and make a new one.

## Install the Claude plugin

In Claude Code:

```
/plugin marketplace add EOLPH/beehours-ai
/plugin install beehours@beehours
```

Paste your key when asked, restart Claude Code, run `/mcp` and check that `beehours` is connected. Then ask: "What projects am I on?"

Update later with `/plugin marketplace update beehours`.

## Use the skills with other agents

```bash
npx skills add EOLPH/beehours-ai
```

Store your key in the `BEEHOURS_API_KEY` environment variable. Details are in [skills/README.md](skills/README.md).

## Connect the MCP server

The server is at `https://app.beehours.com/mcp` and signs in with your API key. Ready-made files for Claude Code, Claude Desktop and Cursor are in [mcp/](mcp/README.md).

Signing in with a "Connect" button (no key to paste) for Claude.ai, ChatGPT and Grok is coming soon.

## Command-line tools

CLI downloads: coming soon.

## License

MIT. See [LICENSE](LICENSE).
