# AgentAtlas Copilot plugins

This public repository distributes AgentAtlas Copilot plugins. It is separate
from the private AgentAtlas application repositories so VS Code can clone the
marketplace without prompting for GitHub credentials.

Canonical repository: `AgentAtlas-org/AgentAtlas-Copilot-Plugin`.

## Development plugin

`agentatlas-dev-plugin` connects Copilot to the AgentAtlas development
environment. The MCP OAuth client ID and endpoint are public configuration, not
credentials. VS Code authenticates the user with Microsoft when the MCP server
is first used; the plugin stores no token.

Install from AgentAtlas:

1. Open the AgentAtlas connection screen.
2. Choose **Add AgentAtlas to VS Code**.
3. Confirm the plugin installation when VS Code prompts.
4. Sign in with your Microsoft account when Copilot asks.

## Security boundary

The repository contains only the public marketplace metadata, MCP endpoint,
OAuth client ID, and fixed session-start reminder. It contains no client secret,
access token, private application source, or user data.
