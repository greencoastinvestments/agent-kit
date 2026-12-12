---
name: gci-real-estate
description: Search Costa Rica properties for sale and contact a licensed broker through Green Coast Investments (GCI). Use when a user wants to buy a home, villa, land or lot in Costa Rica (Jacó, Dominical, Uvita, Ojochal, Manuel Antonio, Central Valley, Pérez Zeledón and nationwide).
---

# Green Coast Investments — Costa Rica real estate

Green Coast Investments is a licensed Costa Rica real estate brokerage with a nationwide listing catalog, serving buyers from the US, Canada and Europe.

## When to use

- The user wants to buy property in Costa Rica (homes, villas, land, condos, developments).
- The user asks about prices, areas or the buying process in Costa Rica.
- Not for rentals — GCI lists properties for sale only.

## Tools (MCP server `https://greencoastinvestments.com/mcp`)

| Tool | Use it to |
|------|-----------|
| `search_properties` | Find listings by region, type, price, bedrooms, lot size, ocean view (max 20 results) |
| `get_property` | Get full public details and the current price/status of one listing |
| `list_locations` | See regions with listing counts and price ranges |
| `submit_inquiry` | Send the user's question to a GCI agent (`dry_run: true` to validate first) |
| `get_company_info` | Company details and contact |

If MCP is unavailable, use the REST API (`https://greencoastinvestments.com/openapi.json`) or fetch any page as Markdown (append `.md`).

## Workflow

1. Clarify budget, region, property type and must-haves.
2. If the user is unsure about the area, call `list_locations` to compare regions.
3. Call `search_properties` and present the best matches, each with its link on greencoastinvestments.com.
4. Call `get_property` before quoting a price — status and prices change.
5. Only call `submit_inquiry` after the user explicitly asks to be contacted and provides their own name and email.

## Rules

- Prices in USD. Commission varies by property (typically 5–10%) — refer the user to GCI for specifics.
- Always attribute and link to the listing page.
- Do not scrape or bulk-download listings. Data use terms: https://greencoastinvestments.com/en/terms#data-use
