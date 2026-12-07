# US Liquor License Applications & Permits (+ Standby MCP Server)

- **Apify Store:** https://apify.com/illuminix/us-liquor-licenses-mcp
- **Standby MCP Endpoint:** `https://illuminix--us-liquor-licenses-mcp.apify.actor/mcp`

Extract, normalize, and monitor **pending liquor license applications, newly approved bars & restaurants, upcoming renewals, legal owners, DBA names, and contact phones** across **11 live US statewide and municipal Socrata open-data feeds** with zero proxies and zero logins.

## Supported Feeds (`feedKey`)

| Feed Key | Jurisdiction | Lead Type | Official Socrata Endpoint |
| --- | --- | --- | --- |
| `ny_pending` | New York State | Pending Application | `https://data.ny.gov/resource/f8i8-k2gm.json` |
| `ny_active` | New York State | Active License | `https://data.ny.gov/resource/9s3h-dpkz.json` |
| `tx_pending` | Texas | Pending Application | `https://data.texas.gov/resource/mxm5-tdpj.json` |
| `tx_active` | Texas | Active License | `https://data.texas.gov/resource/7hf9-qc9f.json` |
| `co_approved` | Colorado | Newly Approved | `https://data.colorado.gov/resource/htyp-tqzh.json` |
| `co_active` | Colorado | Active License | `https://data.colorado.gov/resource/ier5-5ms2.json` |
| `ct_active` | Connecticut | Active License | `https://data.ct.gov/resource/gwv2-eswx.json` |
| `mo_new` | Missouri | Newly Approved | `https://data.mo.gov/resource/dymb-xy5c.json` |
| `wa_renewals` | Washington | Upcoming Renewal (Phones) | `https://data.wa.gov/resource/9dee-kzm5.json` |
| `montgomery_md` | Montgomery County, MD | Active License | `https://data.montgomerycountymd.gov/resource/c6rw-fazn.json` |
| `nola_abo` | New Orleans, LA | Active License | `https://data.nola.gov/resource/qfg2-kjjz.json` |

## Exposed MCP Tools

- `list_supported_liquor_feeds()`
- `search_liquor_licenses(feed, zip_code, keyword, only_active, limit)`

## Sample Normalized Output

```json
{
  "feedKey": "ny_pending",
  "jurisdiction": "New York State",
  "state": "NY",
  "sourceDataset": "New York SLA Pending Liquor License Applications",
  "leadType": "Pending Application",
  "licenseOrAppId": "NA-0111-26-209445",
  "dbaName": "LA VICTORIA, LLC",
  "legalOwner": "LA VICTORIA, LLC",
  "contactPhone": "",
  "licenseType": "Restaurant",
  "status": "Reconsideration",
  "address": "77-81 Congress St",
  "city": "Troy",
  "zipCode": "12180",
  "issuedOrSubmittedDate": "2026-04-21T12:07:00.000",
  "expirationDate": "",
  "county": "Rensselaer",
  "sourceEndpoint": "https://data.ny.gov/resource/f8i8-k2gm.json"
}
```

## Batch Run Input Example

```json
{
  "feeds": ["ny_pending", "tx_pending", "co_approved", "mo_new", "wa_renewals"],
  "onlyActive": true,
  "keyword": "Restaurant",
  "maxResultsPerFeed": 50,
  "includeRaw": false
}
```

## Pricing (Pay Per Event)

| Event | Description | Price (USD) |
| --- | --- | --- |
| `actor-start` | Flat fee charged once per batch run initialization | `$0.005` |
| `liquor-license-record` | Charged per normalized liquor license lead pushed to the dataset | `$0.003` |
| `mcp-tool-call` | Charged per MCP tool call executed in Standby mode | `$0.010` |
