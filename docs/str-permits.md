# US Short-Term Rental (STR) Permits & Licenses (+ Standby MCP Server)

- **Apify Store:** https://apify.com/illuminix/us-str-permits-mcp-actor
- **Standby MCP Endpoint:** `https://illuminix--us-str-permits-mcp-actor.apify.actor/mcp`

Extract, normalize, and monitor **active municipal short-term rental (Airbnb/Vrbo) permits, host registrations, license types, and expiration dates** across **13 US municipal open-data registries** (Socrata, CKAN, ArcGIS FeatureServer/MapServer, and CSV).

## Supported Cities (`cityKey`)

| City / Jurisdiction | `cityKey` | Dataset | Portal Type / Endpoint |
| --- | --- | --- | --- |
| Chicago, IL | `chicago` | Active Shared Housing Registrations | Socrata (`data.cityofchicago.org/resource/qfyy-956j.json`) |
| Austin, TX | `austin` | Short-Term Rental Locations | Socrata (`data.austintexas.gov/resource/2fah-4p7e.json`) |
| Seattle, WA | `seattle` | Short-Term Rental Licenses | Socrata (`data.seattle.gov/resource/s7df-xba4.json`) |
| Nashville, TN | `nashville` | Residential Short-Term Rental Permits | Metro Nashville ArcGIS FeatureServer |
| San Diego, CA | `sandiego` | Active STRO Licenses | CSV (`seshat.datasd.org/stro_licenses/stro_licenses_datasd.csv`) |
| New Orleans, LA | `nola_rentals` | Vacation Rentals & STR Capacity | Socrata (`data.nola.gov/resource/rbhq-zbz9.json`) |
| New Orleans, LA | `nola_permits` | STR Permit Applications & Host Names | Socrata (`data.nola.gov/resource/en36-xvxg.json`) |
| Boston, MA | `boston` | Short-Term Rental Registrations & Eligibility | CKAN (`data.boston.gov/api/3/action/datastore_search`) |
| Kansas City, MO | `kcmo_complaints` | STR Enforcement & 311 Investigations | Socrata (`data.kcmo.org/resource/6cgx-tx5z.json`) |
| Denver, CO | `denver` | City of Denver Short-Term Rental Licenses | Socrata (`data.colorado.gov/resource/f3vc-vat3.json`) |
| Orlando, FL | `orlando` | Orlando Short-Term Rental Licenses | Socrata (`data.cityoforlando.net/resource/ssrj-rbua.json`) |
| Norfolk, VA | `norfolk` | Short-Term Rental Registrations | Socrata (`data.norfolk.gov/resource/7mjv-xiqs.json`) |
| Scottsdale, AZ | `scottsdale` | Licensed Short-Term Rentals | City of Scottsdale ArcGIS MapServer |

## Exposed MCP Tools

- `list_supported_str_cities()`
- `search_str_permits(city, zip_code, keyword, only_active, limit)`

## Sample Normalized Output

```json
{
  "cityKey": "chicago",
  "city": "Chicago",
  "state": "IL",
  "sourceDataset": "Chicago Active Shared Housing Registrations",
  "permitId": "R26000143805",
  "hostOrOperator": "Lake Mitchell",
  "contactPhone": "",
  "licenseType": "",
  "propertyType": "",
  "address": "6554 S Champlain AVE Unit 2, Chicago, IL 60637, United States",
  "zipCode": "60637",
  "status": "APPROVED",
  "issuedOrUpdatedDate": "2026-06-26T00:00:00.000",
  "expirationDate": "2027-06-15T00:00:00.000",
  "bedroomLimit": "",
  "guestLimit": "",
  "ownerOccupied": "",
  "sourceUrl": "",
  "sourceEndpoint": "https://data.cityofchicago.org/resource/qfyy-956j.json"
}
```

## Batch Run Input Example

```json
{
  "cities": ["chicago", "nashville", "sandiego", "denver", "orlando"],
  "onlyActive": true,
  "maxResultsPerCity": 50,
  "includeRaw": false
}
```

## Pricing (Pay Per Event)

| Event | Description | Price (USD) |
| --- | --- | --- |
| `actor-start` | Flat fee charged once per batch run initialization | `$0.005` |
| `str-permit-record` | Charged per normalized STR permit record pushed to the dataset | `$0.003` |
| `mcp-tool-call` | Charged per MCP tool call executed in Standby mode | `$0.010` |
