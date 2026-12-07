# US Municipal Code & Building Violations Leads (+ Standby MCP Server)

- **Apify Store:** https://apify.com/illuminix/us-code-violations-mcp-actor
- **Standby MCP Endpoint:** `https://illuminix--us-code-violations-mcp-actor.apify.actor/mcp`

Extract, normalize, and score **open municipal building, housing, and code-compliance violations** across **13 US jurisdictions** using official public Socrata open-data APIs—with zero proxies and zero logins.

## Supported Cities (`cityKey`)

| City / Jurisdiction | `cityKey` | Dataset | Official Socrata Endpoint |
| --- | --- | --- | --- |
| Chicago, IL | `chicago` | Chicago Building Violations | `https://data.cityofchicago.org/resource/22u3-xenr.json` |
| New York City, NY (HPD) | `nyc_hpd` | NYC HPD Housing Maintenance Violations | `https://data.cityofnewyork.us/resource/wvxf-dwi5.json` |
| New York City, NY (DOB) | `nyc_dob` | NYC DOB Violations | `https://data.cityofnewyork.us/resource/3h2n-5cm9.json` |
| Austin, TX | `austin` | Austin Code Compliance Cases | `https://data.austintexas.gov/resource/6wtj-zbtb.json` |
| San Francisco, CA | `sf` | San Francisco DBI Notices of Violation | `https://data.sf.gov/resource/nbtm-fbw5.json` |
| Seattle, WA | `seattle` | Seattle SDCI Code Violations & Complaints | `https://data.seattle.gov/resource/ez4a-iug7.json` |
| Kansas City, MO | `kcmo` | Kansas City Dangerous Buildings Cases | `https://data.kcmo.org/resource/ax3m-jhxx.json` |
| New Orleans, LA | `nola` | New Orleans Code Enforcement Cases | `https://data.nola.gov/resource/u6yx-v2tw.json` |
| Montgomery County, MD | `montgomery_md` | Montgomery County Housing Code Violations | `https://data.montgomerycountymd.gov/resource/k9nj-z35d.json` |
| Los Angeles, CA | `la` | Los Angeles LADBS Open Code Enforcement Cases | `https://data.lacity.org/resource/u82d-eh7z.json` |
| Buffalo, NY | `buffalo` | Buffalo Code Violations | `https://data.buffalony.gov/resource/ivrf-k9vm.json` |
| Mesa, AZ | `mesa` | Mesa Code Compliance Cases | `https://data.mesaaz.gov/resource/hgf6-yenu.json` |
| Norfolk, VA | `norfolk` | Norfolk Code Enforcement Violations | `https://data.norfolk.gov/resource/agip-sqwc.json` |

## Exposed MCP Tools

- `list_supported_cities()`
- `search_code_violations(city, since_date, zip_code, keyword, only_open, limit)`

## Sample Normalized Output

```json
{
  "cityKey": "nyc_hpd",
  "city": "New York City",
  "state": "NY",
  "sourceDataset": "NYC HPD Housing Maintenance Violations",
  "recordId": "123456",
  "address": "410 WEST 45 STREET",
  "zipCode": "10036",
  "violationDate": "2026-04-01T00:00:00.000",
  "status": "Open",
  "category": "C",
  "description": "FIRE ESCAPE CORRODED AND UNSAFE",
  "distressSeverity": "high",
  "sourceEndpoint": "https://data.cityofnewyork.us/resource/wvxf-dwi5.json"
}
```

## Batch Run Input Example

```json
{
  "cities": ["chicago", "sf", "seattle", "la"],
  "sinceDate": "2026-01-01",
  "keyword": "roof",
  "onlyOpen": true,
  "maxResultsPerCity": 50,
  "includeRaw": false
}
```

## Pricing (Pay Per Event)

| Event | Description | Price (USD) |
| --- | --- | --- |
| `actor-start` | Flat fee charged once per batch run initialization | `$0.005` |
| `violation-record` | Charged per normalized violation record pushed to the dataset | `$0.002` |
| `mcp-tool-call` | Charged per MCP tool call executed in Standby mode | `$0.010` |
