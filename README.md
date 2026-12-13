[![Axis Agent Tools MCP connector](https://glama.ai/mcp/connectors/io.github.LeakLive/axis-agent-tools/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.LeakLive/axis-agent-tools)

# Axis Agent Tools

Three pay-per-event tools an AI agent can call directly: bulk email
verification, FDA recall monitoring, and CPSC recall monitoring.
One MCP URL pins all three into your agent's tool list. No separate
server to install or host.

## Connect

Claude Code:

```bash
claude mcp add axis-agent-tools "https://mcp.apify.com/?tools=actors,docs,coppery_pochard/bulk-email-verifier,coppery_pochard/fda-recall-new-items,coppery_pochard/cpsc-recall-new-items" -t http
```

Cursor, VS Code, or any MCP client that takes a remote URL:

```json
{
  "mcpServers": {
    "axis-agent-tools": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=actors,docs,coppery_pochard/bulk-email-verifier,coppery_pochard/fda-recall-new-items,coppery_pochard/cpsc-recall-new-items"
    }
  }
}
```

Authenticate with your Apify account when your client asks, or send
`Authorization: Bearer <your Apify API token>`. Agents without an
Apify account can pay per run through the agentic payment rails the
Apify MCP server supports (x402, Skyfire, AGI prepaid token).

## Tools

| Tool | What it returns | Price |
| --- | --- | --- |
| bulk-email-verifier | One row per unique email: status valid, risky, invalid, or unknown, 0-100 score, MX hosts, disposable, role, free provider, typo fix, SPF, DMARC. Duplicates removed, never charged. | $0.49 per 1,000 emails checked |
| fda-recall-new-items | Only FDA food, drug, and device recalls new since your last run: product, reason, firm, classification, date, status. Second run with nothing new returns zero. | $5.00 per 1,000 new items |
| cpsc-recall-new-items | Only CPSC consumer product recalls new since your last run: product, hazard, firm, date, official notice link. Nothing new returns zero. | $5.00 per 1,000 new items |

Cap any run with `maxTotalChargeUsd` in the call options. A ten-cent
cap covers about 200 email checks or about 20 new recall items.

## Example agent prompts

- "Verify these 500 lead emails with bulk-email-verifier, cap the run
  at $0.25, and give me only the valid ones."
- "Check fda-recall-new-items for new food and drug recalls since my
  last run. Cap it at $0.10."
- "Run cpsc-recall-new-items and list any new recalls with the
  official notice link."

## Honest limits

- The email verifier never sends mail and never probes SMTP. It
  cannot confirm one single mailbox exists. It removes addresses
  certain to bounce or hurt sender reputation.
- FDA data comes from openFDA enforcement reports. It does not
  replace official FDA notices for legal decisions.
- CPSC data comes from official SaferProducts data. Confirm against
  the official CPSC notice before pulling product.
- Recall tools remember what they already sent you, per account, so
  scheduled daily runs return only what is new.

## Why agents can afford these

Pay per event only: you pay for emails checked and new items
delivered, not for empty runs. No subscription, no minimum spend
per call beyond the platform floor. First runs can ride the free
monthly platform credit on a free Apify account.
