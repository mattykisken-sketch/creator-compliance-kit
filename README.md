# Creator Compliance Kit (Claude plugin)

A free Claude plugin that teaches Claude to use two paid Apify tools:

| Skill | Apify Actor | What it does |
| --- | --- | --- |
| `find-safe-media` | `credit-ready-media-finder` | Commercial-safe images, video and audio with credit lines |
| `etsy-ai-rules-check` | `etsy-ai-rules-checker` | Etsy listings checked against the Oct 2026 AI and photo rules |

The plugin itself is free. Money comes from the Actor runs, billed by Apify per result or per listing to the user's Apify account, or paid by AI agents over x402. The Claude plugin directory has no payouts, and its policy bars plugins that move money, so this is a storefront, not a product.

## How the connection works

`.mcp.json` points Claude at Apify's hosted MCP server, limited to just these two Actors with the `tools=` parameter. Users sign in to Apify with OAuth the first time; no token is stored in the plugin.
