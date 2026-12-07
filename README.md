# Entity Intel MCP & OpenAPI (`kyb.novrana.com` / `mcp-kyb.novrana.com`)

Public Model Context Protocol (MCP) configuration, OpenAPI 3.1 specification, and n8n workflow template for **Entity Intel by Novrana** - live B2B counterparty KYB, 4-authority global sanctions screening (`US_OFAC_SDN`, `US_OFAC_CONS`, `UN_SC`, `UK_FCDO`), GLEIF Global LEI + Level-2 corporate parent/UBO sanctions contagion, SEC EDGAR, US Multi-State Secretary of State standing (`NY`, `TX`, `CO`, `CT`, `OR`), organizational UCC-1 secured debt liens, and USAspending federal contract diligence.

## Live Endpoints

- **Interactive KYB, Sanctions & UCC Terminal**: https://kyb.novrana.com
- **Remote MCP Server (Streamable HTTP + Base Mainnet USDC x402)**: `https://mcp-kyb.novrana.com/mcp`
- **OpenAPI 3.1 Spec**: [openapi.json](./openapi.json) (`https://kyb.novrana.com/openapi.json`)
- **MCP Server Card**: `https://mcp-kyb.novrana.com/.well-known/mcp/server-card.json`
- **A2A Agent Card**: `https://kyb.novrana.com/.well-known/agent.json`

## Quick Connect (Claude Desktop / Cursor / Windsurf / Cline)

Copy [mcp_config.json](./mcp_config.json) into your MCP client settings:

```json
{
  "mcpServers": {
    "entity-intel": {
      "type": "streamable-http",
      "url": "https://mcp-kyb.novrana.com/mcp"
    }
  }
}
```

Discovery calls (`initialize`, `tools/list`, `prompts/list`, `prompts/get`, `ping`) are free. Tool executions support automatic x402 Base Mainnet USDC micropayments via `https://facilitator.payai.network` (with zero-mischarge protection if an upstream validation error occurs) or `Authorization: Bearer <MCP_API_KEY>`.

## MCP Tools & Pricing (Base Mainnet USDC)

| Tool | Price (USDC) | Description |
| :--- | :--- | :--- |
| `screen_counterparty` | `$0.020` | 360-degree KYB score (`0-100`), grade (`A-F`), disposition (`APPROVE \| REVIEW \| BLOCK`), 4-authority sanctions (`OFAC SDN/CONS, UN SC, UK FCDO`), GLEIF LEI + Level-2 UBO parent contagion, SEC CIK, State SOS (`NY, TX, CO, CT, OR`), UCC-1 liens, and USAspending awards |
| `check_sanctions_aml` | `$0.010` | Sub-20ms D1 FTS5 + Jaro-Winkler / Token-Set screening across US OFAC SDN, US OFAC Consolidated (`CMIC/SSI/FSE`), UN Security Council, and UK FCDO |
| `lookup_corporate_registrations` | `$0.015` | Multi-state US Secretary of State standing + GLEIF Global LEI (with Level-2 Direct & Ultimate Parent hierarchy) + SEC EDGAR lookup |
| `inspect_ucc_liens` | `$0.015` | Organizational UCC-1 financing statements and senior bank/equipment lenders (`CO` 3-table join & `CT`) |
| `compare_counterparties_kyb` | `$0.025` | Side-by-side KYB & risk matrix across 2 to 5 candidate suppliers |
| `generate_kyb_diligence_memo` | `$0.025` | Audit-ready Markdown procurement onboarding or credit underwriting memo |
| `screen_counterparties_batch` | `$0.015` / entity | Parallel KYB screening of up to 25 entities (`concurrency <= 3`) |
| `watch_counterparty_kyb` | `$0.015` | Multi-tenant webhook alert for OFAC sanctions & SOS standing drift |

## n8n Supplier KYB Workflow

Import [n8n/supplier-kyb-sanctions-agent.workflow.json](./n8n/supplier-kyb-sanctions-agent.workflow.json) into n8n to run automated supplier onboarding forms, RFP comparisons, AI compliance officer reviews, Slack escalations, and Google Sheets audit logging.

## License

[MIT](./LICENSE)
