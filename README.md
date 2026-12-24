# FilesOkay skill for AI agents

This skill teaches an AI agent, such as Claude Code, Codex or Cursor, to process files with FilesOkay. The agent finds the right operation, takes the files from your computer, your cloud storage or a link, runs the job on your Workspace's credits and saves the results where you ask.

## Install

1. Connect the FilesOkay MCP server. Add `https://mcp.filesokay.com` to your agent as a remote MCP server, and sign in when it asks. The [MCP server docs](https://filesokay.com/en/docs/mcp) show how in each agent.
2. Add the skill with either command:

```sh
npx skills add filesokay/skills
```

```sh
gh skill install filesokay/skills filesokay
```

You can also copy the `filesokay` folder into your agent's skills folder.

Every new FilesOkay account gets 50 free credits, which work through the MCP server too. When they're used up, choose a [plan](https://filesokay.com/en/pricing) to keep going.

## License

MIT. See [LICENSE](LICENSE).
