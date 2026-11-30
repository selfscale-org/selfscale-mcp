# SelfScale for Cursor

Your social media brain inside Claude and Cursor: voice, analytics, trends and drafts.

This repository contains only the public plugin configuration. The MCP server itself is hosted at [https://selfscale.app/api/mcp](https://selfscale.app/api/mcp).

## Install

### From the Cursor Marketplace

Once the listing is approved, open Customize in Cursor, search for SelfScale, and install it.

### Add the connector yourself

1. Open Cursor Settings, then MCP.
2. Add a new remote server with this URL:

```json
{
  "mcpServers": {
    "selfscale": {
      "url": "https://selfscale.app/api/mcp"
    }
  }
}
```

3. When Cursor prompts you, sign in to SelfScale and approve access.

### From cursor.directory

Once the community listing is live, install SelfScale from [cursor.directory](https://cursor.directory).

## Sign in

A SelfScale account is required. MCP access is included with Standard, Premium and Pro. Sign-in uses OAuth. Cursor registers itself as a public client (dynamic client registration and PKCE). You do not paste an API key or client secret into this plugin.

`read` is always on and does not change anything or use credits. Other permissions (`connections`, `write`, `spend`, `publish`) stay off unless you turn them on. You can disconnect the app in SelfScale under Settings, Developer, Connected apps.

Write, spend and publish actions should be confirmed in the client before they run.

## What you can ask

- What did my best LinkedIn posts this month have in common?
- What is trending in my niche this week?
- Read my SelfScale Voice Identity, then summarize my writing rules.
- Show me the drafts I have not approved yet.

Full tool documentation: [https://selfscale.app/docs/mcp](https://selfscale.app/docs/mcp)

## Links

- Product: [https://selfscale.app/?utm_source=cursor_marketplace&utm_medium=directory&utm_campaign=mcp_listings](https://selfscale.app/?utm_source=cursor_marketplace&utm_medium=directory&utm_campaign=mcp_listings)
- MCP docs: [https://selfscale.app/docs/mcp](https://selfscale.app/docs/mcp)
- Privacy: [https://selfscale.app/privacy](https://selfscale.app/privacy)
- Terms: [https://selfscale.app/terms](https://selfscale.app/terms)
- Support: [https://selfscale.app/support](https://selfscale.app/support) or support@selfscale.app

## License

MIT. See [LICENSE](LICENSE).
