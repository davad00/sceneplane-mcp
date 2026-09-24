# Connect Sceneplane to Cline

Sceneplane is a hosted Blender MCP service. This repository contains public connection documentation, not a local Blender server. Do not install Blender, Docker, or a local server to use this endpoint.

1. Ask the user to create or sign in to their account at https://sceneplane.online/launch and open **Connect agent** in the dashboard.
2. Configure one remote server named `sceneplane` at `https://mcp.sceneplane.online/v1` using **Streamable HTTP**. In Cline JSON, the transport value is `streamableHttp`; do not copy another client's `http` value or use SSE.
3. Use the client's supported browser authentication flow if available. Otherwise ask the user to enter a Sceneplane dashboard API key privately in the client's authorization-header settings. Never put credentials in a prompt, public issue, repository, screenshot, or log.
4. Preserve other configured MCP servers and the user's approval settings. Do not enable automatic approval of all tools.
5. Check that Cline discovers the server's tools. Ask it to use the read-only account/budget tool to check the connection. Do not create a project, run Blender jobs, or spend compute merely to verify installation.

For Cline configurations using private authorization headers, the entry has this shape. Replace the placeholder only in private client settings:

```json
{
  "mcpServers": {
    "sceneplane": {
      "type": "streamableHttp",
      "url": "https://mcp.sceneplane.online/v1",
      "headers": {
        "Authorization": "Bearer YOUR_SCENEPLANE_API_KEY"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Use Cline's **Configure MCP Servers** action to locate its active configuration. For CLI versions, consult that version's `cline mcp` help rather than guessing a configuration path.

If authentication fails, report the failure without exposing credentials. A health check from another client does not establish that Cline connected successfully.

Once connected, follow the first-project prompt in [README.md](README.md). Free includes 30 compute minutes per month with no credit card; the AI client may charge separately for its model usage.
