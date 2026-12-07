# US Public Records & Property Intelligence MCP Servers

[![mcptry](https://mcptry.com/badge/io.github.illuminix214/us-code-violations)](https://mcptry.com/servers/io.github.illuminix214/us-code-violations)

Hosted **Streamable HTTP MCP servers** (and batch API Actors on Apify) providing structured, normalized lead and compliance data across **47 live US federal/state/municipal open-data feeds**—covering code violations, short-term rental (STR) permits, commercial elevator/boiler/cooling-tower compliance, and liquor license applications—with **zero proxies, zero municipal logins, and zero setup**.

> This repository contains documentation, `.mcp.json` client configurations, sample schemas, and automation recipes for the hosted Apify Actors below. Source code remains hosted on Apify.

## Hosted MCP Servers & Apify Actors

| MCP Server / Actor | Feeds | Official Endpoints | Apify Store | Streamable HTTP MCP Endpoint | Pricing (Pay Per Event) |
| --- | :---: | --- | --- | --- | --- |
| **US Municipal Code & Building Violations** | **13** | Socrata open data | [Apify Store](https://apify.com/illuminix/us-code-violations-mcp-actor) | `https://illuminix--us-code-violations-mcp-actor.apify.actor/mcp` | `$0.005` start · `$0.002`/record · `$0.010`/MCP call |
| **US Short-Term Rental (STR) Permits** | **13** | Socrata, CKAN, ArcGIS, CSV | [Apify Store](https://apify.com/illuminix/us-str-permits-mcp-actor) | `https://illuminix--us-str-permits-mcp-actor.apify.actor/mcp` | `$0.005` start · `$0.003`/record · `$0.010`/MCP call |
| **US Commercial Elevator, Boiler & Cooling Towers** | **10** | Socrata open data | [Apify Store](https://apify.com/illuminix/us-mech-equipment-mcp) | `https://illuminix--us-mech-equipment-mcp.apify.actor/mcp` | `$0.005` start · `$0.004`/record · `$0.010`/MCP call |
| **US Liquor License Applications & Permits** | **11** | Socrata open data | [Apify Store](https://apify.com/illuminix/us-liquor-licenses-mcp) | `https://illuminix--us-liquor-licenses-mcp.apify.actor/mcp` | `$0.005` start · `$0.003`/record · `$0.010`/MCP call |

*(Note on pricing: prices in USD; Apify Store subscription tier discounts of **10% / 20% / 30% off** apply for Bronze / Silver / Gold subscribers. See each Actor's [Apify Store](https://apify.com/illuminix) page for live billing details.)*

### Ready-to-Run 1-Click Apify Store Presets (Tasks)

- [Roof & Structural Code Violations (Top US Cities)](https://apify.com/illuminix/us-code-violations-mcp-actor/examples/roof-structural-code-violations)
- [Active STR Permits with Host Contacts & Expirations](https://apify.com/illuminix/us-str-permits-mcp-actor/examples/active-str-permits-host-contacts)
- [Elevator, Cooling Tower & Boiler Leads (NYC, Chicago, Austin)](https://apify.com/illuminix/us-mech-equipment-mcp/examples/elevator-cooling-tower-boiler-leads)

---

## Quick Start: Connect All 3 Servers (`.mcp.json`)

Add [configs/mcp-all-servers.json](./configs/mcp-all-servers.json) to Claude Desktop, Claude Code (`.mcp.json`), Cursor, Windsurf, or VS Code using your free or paid Apify API token:

```json
{
  "mcpServers": {
    "us-code-violations": {
      "url": "https://illuminix--us-code-violations-mcp-actor.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    },
    "us-str-permits": {
      "url": "https://illuminix--us-str-permits-mcp-actor.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    },
    "us-mech-equipment": {
      "url": "https://illuminix--us-mech-equipment-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    },
    "us-liquor-licenses": {
      "url": "https://illuminix--us-liquor-licenses-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

> **Cold-start note:** Hosted Standby containers scale down after 60s of inactivity. The first MCP request after an idle period may take ~15–30 seconds while the container warms up; subsequent calls return immediately. Ensure your MCP client allows a 30s+ initial handshake timeout.

---

## Exposed MCP Tools

### 1. US Municipal Code & Building Violations ([full docs](./docs/code-violations.md))
- `list_supported_cities()` — Lists all 13 supported jurisdictions (`chicago`, `nyc_hpd`, `nyc_dob`, `austin`, `sf`, `seattle`, `kcmo`, `nola`, `montgomery_md`, `la`, `buffalo`, `mesa`, `norfolk`).
- `search_code_violations(city, since_date, zip_code, keyword, only_open, limit)` — Queries open building/housing code violations and scores `distressSeverity` (`high`, `medium`, `standard`).

### 2. US Short-Term Rental (STR) Permits & Licenses ([full docs](./docs/str-permits.md))
- `list_supported_str_cities()` — Lists all 13 STR open-data registries (`chicago`, `austin`, `seattle`, `nashville`, `sandiego`, `nola_rentals`, `nola_permits`, `boston`, `kcmo_complaints`, `denver`, `orlando`, `norfolk`, `scottsdale`).
- `search_str_permits(city, zip_code, keyword, only_active, limit)` — Searches active Airbnb/Vrbo registrations, host/operator names, contact phones (where published), license types, and expiration dates.

### 3. US Commercial Elevator, Boiler & Cooling Tower Leads ([full docs](./docs/mech-equipment.md))
- `list_supported_equipment_feeds()` — Lists all 10 commercial equipment & mechanical compliance feeds across 7 US cities (`nyc_elevators`, `nyc_cooling_towers`, `nyc_safety_violations`, `chicago_mech`, `chicago_hvac`, `sf_boilers`, `seattle_conveyance`, `la_mechanical`, `austin_mechanical`, `cincinnati_mech`).
- `search_commercial_equipment(feed, zip_code, keyword, only_active, limit)` — Searches active equipment registrations, cooling tower sampling logs, boiler/conveyance permits, and bureau violations.

### 4. US Liquor License Applications & Permits ([full docs](./docs/liquor-licenses.md))
- `list_supported_liquor_feeds()` — Lists all 11 statewide & municipal liquor license feeds (`ny_pending`, `ny_active`, `tx_pending`, `tx_active`, `co_approved`, `co_active`, `ct_active`, `mo_new`, `wa_renewals`, `montgomery_md`, `nola_abo`).
- `search_liquor_licenses(feed, zip_code, keyword, only_active, limit)` — Searches pending applications, newly approved bars/restaurants, active permits, upcoming renewals, owner entities, and phone contacts.

---

## Example AI Agent Prompts

- *"Check open high-severity roof or structural code violations in Chicago and Los Angeles since 2026-01-01 and group them by ZIP code."*
- *"Find active Short-Term Rental permits in Nashville and Orlando with contact numbers or upcoming expirations, and flag owner-occupied vs commercial operators."*
- *"List NYC DOHMH registered cooling towers in ZIP 10013 and recent Chicago Refrigeration/Ventilation bureau violations for HVAC outreach."*

---

## Batch Automation & Recipes

Looking for scheduled CRM/Google Sheets pipelines via Apify REST API, **n8n**, **Make.com**, or **Claude**? See [recipes/README.md](./recipes/README.md).

---

## Official MCP Registry

All four hosted Streamable HTTP servers include manifests (`server.json`) for publishing to `registry.modelcontextprotocol.io`:

- `io.github.illuminix214/us-code-violations` ([manifest](./registry/us-code-violations/server.json))
- `io.github.illuminix214/us-str-permits` ([manifest](./registry/us-str-permits/server.json))
- `io.github.illuminix214/us-mech-equipment` ([manifest](./registry/us-mech-equipment/server.json))
- `io.github.illuminix214/us-liquor-licenses` ([manifest](./registry/us-liquor-licenses/server.json))
