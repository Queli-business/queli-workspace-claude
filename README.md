# Queli Workspace

Queli Workspace brings your company's Queli workspace into Claude and ChatGPT:
records, documents, permitted finance data, employee tasks and procedures, shared
client handoffs, email and synchronized calendar events. Each person signs in to
their own company workspace, and the workspace's current permissions apply to
every request.

## Connect

- **Claude (web, desktop and mobile):** install the plugin, open its Connectors
  tab and connect Queli Workspace, then sign in with your work email. On Team and
  Enterprise plans an Owner adds the connector for the organization and each
  member connects their own account.
- **Claude Code:** the plugin's MCP server is added with the plugin. Run `/mcp`
  and sign in to Queli Workspace.
- **ChatGPT:** install Queli Workspace from the Plugins directory and connect your
  account.

## Changes need your approval

Task, procedure, handoff, email and calendar changes are prepared as an exact
preview first. In Claude and ChatGPT you approve the preview in an inline card.
In Claude Code you open the preview's link and approve it on a Queli page while
signed in to your workspace. Chat text never approves a change.

## Data

The plugin runs no code on your computer. It contains a skill that guides the
assistant and one MCP server entry, `https://connect.queli-makra.com/api/mcp`,
which you authorize through OAuth. Requests and results pass between the
assistant and your company's Queli application; the connection itself stores no
business data. Email sends and calendar events use only your own connected
accounts.

## Support

- Support: https://www.queli.ai/contact
- Privacy policy: https://www.queli.ai/privacy
- Terms of service: https://www.queli.ai/terms-of-service
