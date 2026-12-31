---
title: "Altworthy"
description: "Find alternatives to Big Tech apps and compare ownership, pricing and licensing with dated sources."
category: "mcp-servers"
tags: ["search", "software alternatives", "ownership", "source attribution"]
tech_stack: ["MCP", "Streamable HTTP", "Claude Code", "Codex"]
---

If you want to move a site off Google Analytics, ask your coding assistant to compare replacements before you change the tracking code. Altworthy lets you check who owns each product, which licenses apply and what you can use for free. You can compare up to four products at a time.

## Connect your assistant

In Claude Code, run the following command.

```sh
claude mcp add --transport http altworthy https://altworthy.com/mcp
```

For clients that read `mcpServers` and support Streamable HTTP, merge this entry into your configuration.

```json
{
  "mcpServers": {
    "altworthy": {
      "type": "http",
      "url": "https://altworthy.com/mcp"
    }
  }
}
```

Lookups are free without an account or API key. The daily limit is 1,000 products per person or address. Submitting a product or correction and checking its status require OAuth.

## Compare analytics tools

> Use Altworthy to find alternatives to Google Analytics. Compare Matomo, Countly and OpenPanel by owner, license and free plan. Show the dated sources and flag any missing information.

Run `find_alternatives` with `{"app":"google-analytics","limit":3}` to check the connection. Use the product identifiers in the response with `compare_products`. Check the linked pricing pages before choosing a plan.

[Setup guide and examples for other clients](https://altworthy.com/agents)
