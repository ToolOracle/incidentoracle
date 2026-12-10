# 🚨 incidentOracle

> **Status (2026-12-10): temporarily unavailable.** The endpoint answers HTTP 503; the server is not available for use and nothing is sold for it.

**DORA Execution MCP Server** | Part of [ToolOracle](https://tooloracle.io)

![Tools](https://img.shields.io/badge/MCP_Tools-12-10B898?style=flat-square)
![Status](https://img.shields.io/badge/Status-Unavailable-9E9E9E?style=flat-square)
![Bus](https://img.shields.io/badge/Oracle_Bus-Connected-00C853?style=flat-square)

## Quick Connect (unavailable: endpoint answers HTTP 503)

```bash
# Claude Desktop / Cursor / Windsurf
npx -y mcp-remote https://tooloracle.io/incident/mcp/
```

```json
// claude_desktop_config.json
{
  "mcpServers": {
    "incidentoracle": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://tooloracle.io/incident/mcp/"]
    }
  }
}
```

## Tools (12)

| Tool | Description |
|------|-------------|
| `log_incident` | Log a new ICT-related incident. First step in the DORA incident management proce |
| `classify_incident` | Classify an incident against the 6 DORA criteria (RTS 2024/1772).  |
| `major_incident_check` | Quick check: would these criteria values classify as a MAJOR incident?  |
| `initial_notification` | Generate the 4h initial notification for a MAJOR incident (ITS 2025/302 Annex I) |
| `intermediate_report` | Generate the 72h intermediate report for a MAJOR incident (ITS 2025/302).  |
| `final_report` | Generate the 1-month final report with root cause analysis and lessons learned. |
| `deadline_tracker` | Track all active MAJOR incident reporting deadlines. Shows overdue and upcoming. |
| `reclassify` | Reclassify an incident (MAJOR to NON-MAJOR or vice versa).  |
| `incident_stats` | Dashboard: total/open/major incidents, overdue deadlines, by severity/status. |
| `cyber_threat_notify` | Voluntary notification of a significant cyber threat (Art. 19(2)).  |
| `incident_log` | Full incident register with filters (status, classification, severity, search). |
| `health_check` | Server status. |

## Pricing

Not available while the server is unavailable (no free tier, no paid tier). ToolOracle's paid endpoints (x402-v2, USDC on Base) are listed at https://tooloracle.io/.well-known/x402.

## Part of ToolOracle

incidentOracle is one of **42 specialized MCP servers** in the [ToolOracle](https://tooloracle.io) ecosystem.

### DORA Coverage

**Related Oracles:**
- [FeedOracle](https://feedoracle.io) — Evidence-grade compliance data infrastructure
- [ToolOracle](https://tooloracle.io) — MCP server platform

## Links

- 🌐 Endpoint (unavailable, HTTP 503): `https://tooloracle.io/incident/mcp/`
- 📚 Docs: [tooloracle.io/docs](https://tooloracle.io/docs)
- 🏠 Platform: [tooloracle.io](https://tooloracle.io)

---

*Built by [FeedOracle](https://feedoracle.io) — Evidence by Design*
