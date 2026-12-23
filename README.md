# Apogee

Apogee runs apps whose rules are proven. This plugin connects your AI agent to your Apogee projects. The agent reads Apogee's guide, helps you design your app's tables, roles and actions, writes and builds each action's logic, and runs the project's lifecycle with you in the Apogee Deployment Suite, Apogee's console.

A person stays in charge. The agent can ask for promotion to Production, a reset of Staging, a new version or its cancellation, and a new service key; each waits until you confirm it with one click in the console. Steps you sign with your fuel depot wallet, such as deploying the contracts and adding fuel, stay in the console.

The plugin runs nothing on your machine. It holds the address of Apogee's MCP server, `https://apogee.gweb3.io/mcp`, and a skill that carries Apogee's guide.

## Install

When your agent first connects, a tab opens on Apogee's approval page. Sign in, tick **Allow changes** if the agent may edit your projects (otherwise it only reads), and choose how long the connection lasts. The first time, you also accept the terms for AI tools. **Continue without an account** lets the agent read the guide only. Revoke the connection at any time in the console's Settings, under **Connected agents**.

### Claude Code

```
/plugin marketplace add G-Web3-Networks/apogee-plugin
/plugin install apogee@apogee
```

Then run `/mcp` and sign in. To add only the server: `claude mcp add --transport http apogee https://apogee.gweb3.io/mcp`.

### Claude (web and desktop app)

In **Customize > Plugins**, choose **Add > Add marketplace**, enter `G-Web3-Networks/apogee-plugin` and install Apogee, then connect its connector on the plugin's page. To add only the server, choose **Customize > Connectors > Add > Add custom connector** and enter the address above. On Team and Enterprise plans, an Owner adds the connector first.

### ChatGPT

Once Apogee is listed, find it in ChatGPT's plugin directory. Until then, in a Business, Enterprise or Edu workspace on the web, open **Plugins**, choose **+ > Add custom MCP server** and enter the address above.

### Other agents

- **Codex:** `codex mcp add apogee --url https://apogee.gweb3.io/mcp`, then `codex mcp login apogee`.
- **Gemini CLI:** `gemini mcp add --transport http apogee https://apogee.gweb3.io/mcp`.
- **VS Code:** `code --add-mcp '{"name":"apogee","type":"http","url":"https://apogee.gweb3.io/mcp"}'`.
- **Cursor:** in `.cursor/mcp.json`, `{"mcpServers":{"apogee":{"url":"https://apogee.gweb3.io/mcp"}}}`.

Any other agent that connects to remote MCP servers can use the same address and sign in when asked.

## What it never asks for

Apogee never asks for a recovery phrase, a private key or your webhook secret, and no tool takes one. If you paste one into a conversation, treat it as exposed and replace it.

## Support

Open an issue at https://github.com/G-Web3-Networks/apogee-plugin/issues.

## Maintainers

`skills/apogee/` and `.mcp.json` are generated: the Apogee Deployment Suite's `npm run plugin` writes `SKILL.md` from its guide's description and "For the assistant" section, with the other pages of its `mcp/` folder beside it, and `.mcp.json` from its address.
Change those pages in the Suite and run it again; do not edit them here.
