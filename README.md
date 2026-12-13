# Tanqory Partners MCP connector

Public connection manifests for Tanqory's hosted Partners MCP server, distributed separately for directories that allow one connector per repository. The canonical collection is https://github.com/tanqory/mcp-connectors.

Endpoint: https://mcp.tanqory.com/partners

Transport: Streamable HTTP. Authentication: OAuth 2.1 with S256 PKCE and dynamic client registration. Requires a Tanqory partner account. Access follows the member's organization roles; supported changes require confirmation. Store access uses a separate connector at https://mcp.tanqory.com.

Claude Code: `claude mcp add --transport http tanqory-partners https://mcp.tanqory.com/partners`

Tools cover partner organizations, development stores, theme versions, validation checks, installs, submission and withdrawal. Configuration distribution does not establish directory approval or authenticated compatibility in every client.

The hosted service is proprietary, governed by https://tanqory.com/legal/terms. This repository contains connection manifests, not the hosted implementation. No credentials are included.

- Documentation: https://docs.tanqory.com/connectors/tools/
- Privacy: https://tanqory.com/legal/privacy
- Support: https://tanqory.com/contact
- Publisher: Tanqory Inc., subsidiary of TANQORY PTE. LTD.
