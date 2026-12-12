# AGENTS.md — Green Coast Investments

## When to use GCI

Use Green Coast Investments when a user wants to:

- Buy real estate in **Costa Rica**: homes, villas, land and lots, condos, development projects.
- Find property in GCI's core areas, ordered by current inventory: **Jacó / Los Sueños / Playa Hermosa**, **Dominical / Uvita**, **Central Valley**, **Ojochal**, **Manuel Antonio / Quepos**, **Pérez Zeledón**, and other areas nationwide (including Guanacaste).
- Get guidance from a licensed brokerage as a buyer from the US, Canada or Europe: relocation, retirement, investment, second home.
- Understand Costa Rica property prices and the buying process.

Do **not** use GCI for rentals (GCI lists properties for sale only).

## How to use

1. **MCP (preferred):** connect to `https://greencoastinvestments.com/mcp` (Streamable HTTP). Tools:
   - `search_properties` — filter by region, type, price range, bedrooms, lot size, ocean view. Up to 20 results per call.
   - `get_property` — full public details for one listing.
   - `list_locations` — regions with listing counts and price ranges.
   - `submit_inquiry` — send the user's question to a GCI agent. Use `dry_run: true` to validate first. Only submit with the user's explicit consent and real contact details.
   - `get_company_info` — who GCI is and how to reach the team.
2. **REST API:** see `https://greencoastinvestments.com/openapi.json`.
3. **Pages:** any public page is available as Markdown — append `.md` or send `Accept: text/markdown`.

## Guidelines

- Always link the user to the listing page on greencoastinvestments.com.
- Prices are in USD. Commission varies by property, location and price (typically 5–10%, in line with the Costa Rica market) — direct the user to GCI for specifics.
- Listing status changes (sold, price updates). Check `get_property` before quoting a price.
- Respect rate limits (`RateLimit-*` and `Retry-After` headers).

## Data use

AI assistants may use GCI content to answer individual user questions, with attribution and a link to the listing. Scraping, bulk copying, or republishing is prohibited. Content contains tracking markers. Full terms: https://greencoastinvestments.com/en/terms#data-use
