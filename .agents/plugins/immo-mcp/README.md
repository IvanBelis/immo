# Immo MCP Plugin (Imino & Apify)

Deze lokale workspace-plugin (`.agents/plugins/immo-mcp/`) activeert **Imino** en **Apify** uitsluitend binnen deze `immo`-projectmap:

- **Imino (`immo-mcp_imino`):** Verbindt met `https://mcp.imino.ai/mcp` via `npx -y mcp-remote@latest`. Bij de eerste verbinding opent `mcp-remote` automatisch je standaardbrowser voor de eenmalige Imino-login en bewaart het OAuth-token lokaal in `~/.mcp-auth`.
- **Apify (`immo-mcp_apify`):** Remote MCP-server (`https://mcp.apify.com`) met Bearer API-token in `mcp_config.json` (uitgesloten in `.gitignore`).
