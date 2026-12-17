# Connect Beehours over MCP

The Beehours MCP server is `https://app.beehours.com/mcp`. It signs in with an API key. Make one at https://app.beehours.com/settings/api-keys (`bh_time_` for time tracking only, `bh_full_` for everything your role can do).

Never commit a key to a repo.

## Claude Code

Set `BEEHOURS_API_KEY` in your environment to your key, then copy `claude-code.mcp.json` to `.mcp.json` in your project. Run `/mcp` to check that `beehours` is connected.

## Cursor

Copy `cursor.mcp.json` to `.cursor/mcp.json` (this project) or `~/.cursor/mcp.json` (every project). It reads `BEEHOURS_API_KEY` from the environment Cursor starts in.

## Claude Desktop

Open Settings, Developer, Edit Config, and merge `claude-desktop_config.json` into the file. Replace `PASTE_YOUR_BEEHOURS_API_KEY_HERE` with your key (keep the word `Bearer` and the space before it). It uses `mcp-remote`, so Node.js must be installed. Restart Claude Desktop.

## Claude.ai, ChatGPT and Grok

A "Connect" sign-in for these is coming soon.
