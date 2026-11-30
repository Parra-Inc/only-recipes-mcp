# Only Recipes MCP

<img src="assets/icon-512.png" width="96" alt="Only Recipes icon">

Connect your AI assistant to [Only Recipes](https://onlyrecipes.app): save,
search and import recipes, manage your grocery list and plan meals from any
chat.

This repo holds install manifests only. The server itself is hosted at
`https://onlyrecipes.app/mcp` (Streamable HTTP, OAuth 2.1). Full docs and the
tool list: https://onlyrecipes.app/ai/mcp

## What it can do

Without signing in: search the public Only Recipes library, open a recipe, and
import a recipe from a link (recipe sites, Instagram, TikTok, YouTube,
Pinterest, Facebook).

After signing in: save recipes (including ones your assistant wrote), edit your
own recipes, organize collections, add ingredients to your grocery list and
check them off, and plan meals on the calendar. Disconnect any time at
https://onlyrecipes.app/oauth/connected-apps.

Try: "Import https://example.com/lasagna and add the ingredients to my grocery
list." or "Plan the salmon for Thursday dinner."

## Install

### Claude (web, desktop, mobile)

Settings, Connectors, Add custom connector, then paste:

```
https://onlyrecipes.app/mcp/claude
```

### Claude Code

```bash
/plugin marketplace add Parra-Inc/only-recipes-mcp
/plugin install only-recipes@only-recipes
```

Or without the plugin:

```bash
claude mcp add --transport http only-recipes https://onlyrecipes.app/mcp/claude
```

### ChatGPT

Search for Only Recipes in the ChatGPT app directory, or see
https://onlyrecipes.app/ai/chatgpt.

### Gemini CLI

```bash
gemini extensions install https://github.com/Parra-Inc/only-recipes-mcp
```

### Cursor

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=only-recipes&config=eyJ1cmwiOiJodHRwczovL29ubHlyZWNpcGVzLmFwcC9tY3AifQ==)

Or add to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "only-recipes": { "url": "https://onlyrecipes.app/mcp" } } }
```

### VS Code

[Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=only-recipes&config=%7B%22name%22%3A%22only-recipes%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fonlyrecipes.app%2Fmcp%22%7D)

### Any other MCP client

Point it at `https://onlyrecipes.app/mcp` (Streamable HTTP). OAuth discovery
is at `https://onlyrecipes.app/.well-known/oauth-protected-resource/mcp`.
Clients that register dynamically need no client ID.

Listed in the official MCP Registry as `app.onlyrecipes/only-recipes`.

## Privacy and support

- Privacy policy: https://onlyrecipes.app/privacy-policy
- Terms: https://onlyrecipes.app/terms
- Support: support@onlyrecipes.app
