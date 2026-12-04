# ATS Signal Fleet — Remote Streamable HTTP MCP & x402 API

Instant B2B hiring velocity, disclosed USD salary bands, and 70+ tech-stack buying signals across **641+ indexed tech & YC domains** (auto-resolving **Greenhouse**, **Ashby HQ**, **Lever**, **SmartRecruiters**, and **Recruitee**).

- **Interactive Web Lookup**: https://ats-signal-x402-api.xiongbojian007.workers.dev
- **Remote Streamable HTTP MCP**: `https://ats-signal-x402-api.xiongbojian007.workers.dev/mcp`
- **x402 v2 Discovery Manifest**: https://ats-signal-x402-api.xiongbojian007.workers.dev/.well-known/x402
- **Agent Spec (`/llms.txt`)**: https://ats-signal-x402-api.xiongbojian007.workers.dev/llms.txt

## Connect via MCP (Claude Code / Cursor / Windsurf / Antigravity)

```json
{
  "mcpServers": {
    "ats-signal-fleet": {
      "url": "https://ats-signal-x402-api.xiongbojian007.workers.dev/mcp"
    }
  }
}
```

### Exposed MCP Tools
1. `lookup_company_hiring_signals({ domain, roleKeyword?, maxJobs? })` — Auto-detects ATS from a company domain and returns live open roles, disclosed USD salaries, 70+ detected tech-stack/SaaS keywords, and department hiring velocity.
2. `detect_company_ats({ domains })` — Fast multi-domain ATS provider & board slug lookup with 7-day hiring surge counts.

## Bulk Access via x402 v2 (`$0.01 USDC` on Base Mainnet)

```bash
curl -X POST "https://ats-signal-x402-api.xiongbojian007.workers.dev/v1/signals" \
  -H "Content-Type: application/json" \
  -d '{"targets":["stripe.com","linear.app","ramp.com"],"requireTechStack":["Snowflake","AWS"]}'
```
