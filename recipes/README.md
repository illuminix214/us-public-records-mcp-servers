# Automation Recipes (Apify API, n8n, Make & Claude)

Ready-to-use workflows connecting these three hosted Actors & MCP servers to spreadsheets, CRMs, and AI agents.

---

## 1. Apify REST API (`curl`) — Run & Export Dataset

Trigger a batch extraction and wait for completion in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/illuminix~us-code-violations-mcp-actor/run-sync-get-dataset-items?token=<APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "cities": ["chicago", "la", "sf"],
    "sinceDate": "2026-01-01",
    "keyword": "roof",
    "onlyOpen": true,
    "maxResultsPerCity": 25
  }'
```

To pull CSV instead of JSON, append `&format=csv`. Swap the Actor ID path segment for:
- `illuminix~us-str-permits-mcp-actor`
- `illuminix~us-mech-equipment-mcp`

---

## 2. Importable n8n Workflow Templates (JSON)

Import either ready-to-run workflow JSON directly in **n8n -> Workflow -> Import from File** and set your `APIFY_TOKEN` environment variable:

- [n8n-code-violations-to-sheets.json](./n8n-code-violations-to-sheets.json) — Weekly Monday schedule querying 5 US cities (`keyword: "roof"`), filtering `distressSeverity == "high"`, and formatting clean fields for Google Sheets, Slack, or HubSpot.
- [n8n-str-permits-outreach.json](./n8n-str-permits-outreach.json) — Weekly Monday schedule fetching active STR permits across Nashville, San Diego, Orlando, Norfolk, and Scottsdale, filtering records with `contactPhone` present, and formatting CRM outreach fields.

---

## 3. Make.com Scenario (STR Renewal Outreach)

1. **Scheduler / Apify Watch Actor Run** (`illuminix/us-str-permits-mcp-actor`) running weekly with `{"cities": ["nashville", "orlando", "norfolk", "scottsdale", "sandiego"], "onlyActive": true, "maxResultsPerCity": 100}`.
2. **Apify Get Dataset Items** -> **Router**:
   - Branch A (`contactPhone != ""`): Push host lead (`hostOrOperator`, `contactPhone`, `address`, `expirationDate`, `bedroomLimit`) to CRM for co-hosting / turnover outreach.
   - Branch B (`expirationDate` within next 60 days): Trigger compliance/insurance renewal campaign.

---

## 4. Claude / Cursor MCP Prompt Templates

### Real Estate & Roofing/Remediation Outreach
> Use `us-code-violations` to fetch up to 25 recent open violations in `chicago` and `la` matching `"roof"` or `"structural"`. Return a markdown table sorted by `distressSeverity` (`high` first) with address, ZIP, violation date, and a short outreach summary for each property.

### Commercial HVAC & Elevator Maintenance Prospecting
> Use `us-mech-equipment` to list open boiler/elevator bureau violations in `chicago_mech` and recent commercial mechanical permits in `austin_mechanical` (`limit=20`). Highlight active contractors, estimated project costs, and building IDs.
