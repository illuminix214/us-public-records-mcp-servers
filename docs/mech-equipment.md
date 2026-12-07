# US Commercial Elevator, Boiler & Cooling Tower Leads (+ Standby MCP Server)

- **Apify Store:** https://apify.com/illuminix/us-mech-equipment-mcp
- **Standby MCP Endpoint:** `https://illuminix--us-mech-equipment-mcp.apify.actor/mcp`

Extract, normalize, and monitor **commercial building mechanical equipment & safety compliance leads**—elevators, boilers, cooling towers (Legionella compliance), commercial HVAC/refrigeration, and mechanical violations—across **10 feeds in 7 US cities** via official open-data APIs.

## Supported Equipment & Compliance Feeds (`feedKey`)

| Feed Key | City | Equipment / Compliance Scope | Endpoint |
| --- | --- | --- | --- |
| `nyc_elevators` | New York City, NY | DOB NOW Elevator Safety Compliance | `https://data.cityofnewyork.us/resource/e5aq-a4j2.json` |
| `nyc_cooling_towers` | New York City, NY | DOHMH Cooling Tower Registrations & Sampling | `https://data.cityofnewyork.us/resource/y4fw-iqfr.json` |
| `nyc_safety_violations` | New York City, NY | DOB Safety Violations (Elevators, Boilers, Facades) | `https://data.cityofnewyork.us/resource/855j-jady.json` |
| `chicago_mech` | Chicago, IL | Boiler & Elevator Bureau Open Violations | `https://data.cityofchicago.org/resource/22u3-xenr.json` |
| `chicago_hvac` | Chicago, IL | Refrigeration & Ventilation Bureau Open Violations | `https://data.cityofchicago.org/resource/22u3-xenr.json` |
| `sf_boilers` | San Francisco, CA | DBI Boiler Permits | `https://data.sf.gov/resource/5dp4-gtxk.json` |
| `seattle_conveyance` | Seattle, WA | Boiler & Conveyance/Elevator Trade Permits | `https://data.seattle.gov/resource/c87v-5hwh.json` |
| `la_mechanical` | Los Angeles, CA | LADBS Commercial Mechanical, HVAC & Elevator Permits | `https://data.lacity.org/resource/67is-svtd.json` |
| `austin_mechanical` | Austin, TX | Commercial Mechanical Trade Permits | `https://data.austintexas.gov/resource/3syk-w9eu.json` |
| `cincinnati_mech` | Cincinnati, OH | Commercial HVAC & Elevator Permits | `https://data.cincinnati-oh.gov/resource/uhjb-xac9.json` |

## Exposed MCP Tools

- `list_supported_equipment_feeds()`
- `search_commercial_equipment(feed, zip_code, keyword, only_active, limit)`

## Sample Normalized Output

```json
{
  "feedKey": "nyc_cooling_towers",
  "city": "New York City",
  "state": "NY",
  "sourceDataset": "NYC DOHMH Cooling Tower Registrations & Sampling",
  "equipmentCategory": "Cooling Tower",
  "deviceOrPermitId": "2000003138",
  "buildingId": "1002857",
  "address": "195 HUDSON ST",
  "zipCode": "10013",
  "status": "Registered",
  "equipmentType": "2 Active Cooling Tower(s)",
  "contractorName": "",
  "estimatedCost": "",
  "lastEventDate": "2015-09-09T00:00:00.000",
  "expirationDate": "",
  "description": "Legionella sample dates: 11/19/2026, 10/21/2026",
  "sourceUrl": "",
  "sourceEndpoint": "https://data.cityofnewyork.us/resource/y4fw-iqfr.json"
}
```

## Batch Run Input Example

```json
{
  "feeds": ["nyc_elevators", "nyc_cooling_towers", "chicago_mech", "la_mechanical", "austin_mechanical"],
  "onlyActive": true,
  "maxResultsPerFeed": 50,
  "includeRaw": false
}
```

## Pricing (Pay Per Event)

| Event | Description | Price (USD) |
| --- | --- | --- |
| `actor-start` | Flat fee charged once per batch run initialization | `$0.005` |
| `equipment-record` | Charged per normalized equipment compliance record pushed to the dataset | `$0.004` |
| `mcp-tool-call` | Charged per MCP tool call executed in Standby mode | `$0.010` |
