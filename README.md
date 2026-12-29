# Prompt2Agent for Claude Code and Codex

Build [Prompt2Agent](https://www.prompt2agent.app) workflows, tools and dashboards from your own coding
agent. The conversation runs on your Claude or Codex subscription. Running a workflow uses your
organization's own model keys or connected machines.

> **Opening soon.** You can install the plugin now. Signing in works once the server opens.

## Claude Code

```sh
claude plugin marketplace add Prompt2Agent/prompt2agent-plugin
claude plugin install prompt2agent@prompt2agent
```

Then run `/mcp` in Claude Code and sign in to `prompt2agent`.

## Codex

```sh
codex plugin marketplace add Prompt2Agent/prompt2agent-plugin
codex plugin add prompt2agent@prompt2agent
codex mcp login prompt2agent
```

## Without the plugin

Any MCP client that supports sign-in can use the server directly:

```sh
claude mcp add --transport http prompt2agent https://mcp.prompt2agent.app/servers/prompt2agent/mcp
codex mcp add prompt2agent --url https://mcp.prompt2agent.app/servers/prompt2agent/mcp
```

## What to expect

- Reading, saving drafts and test runs happen at once.
- Deleting, changing a connection, releasing, and typing a password or key happen on a
  Prompt2Agent page. Your coding agent gives you the link and reads the result afterwards. It never
  sees the password or key.
- If you belong to several organizations, your coding agent names one in every call.
