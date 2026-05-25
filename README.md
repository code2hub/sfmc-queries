# SFMC Query Explorer — sfmc-queries

A collection of categorized SFMC SQL query examples for Marketing Cloud data views, designed to be used with the [SFMC CloudPage Deployment Framework](https://github.com/code2hub/sfmc-cloudpages).

## Repository Structure

```
sfmc-queries/
├── queries.json          ← Categorized SQL examples (the data)
├── queries.cloudpage     ← The CloudPage rendering engine (fetched at runtime)
└── README.md             ← This file
```

## How It Works

1. A CloudPage in SFMC uses the **two-block pattern** (auth block 488418 + execution engine 488419) to fetch `queries.cloudpage` from this repo
2. The `queries.cloudpage` SSJS makes a **second GitHub API call** to fetch `queries.json`
3. The SSJS parses the JSON and renders a full Query Explorer UI with:
   - Category tabs (_Sent, _Open, _Click, _Bounce, _Subscribers, _JourneyActivity)
   - Expandable query cards with syntax-highlighted SQL
   - Copy-to-clipboard buttons
   - Search/filter functionality
   - Manual refresh button (re-fetches from GitHub with cache busting)

## Data Source

The SQL examples are sourced from [dataviews.io](https://dataviews.io), a comprehensive resource for SFMC data view queries.

## Updating Queries

To add or update queries:

1. Edit `queries.json` locally
2. Commit and push to the `main` branch
3. Visit the CloudPage and click **Refresh from GitHub** — the new data loads instantly

No SFMC changes needed. The CloudPage fetches the latest data at runtime.

## Schema

See `queries.json` for the full schema. Each category contains:

```json
{
  "name": "_Sent",
  "description": "Description of the data view",
  "icon": "📤",
  "queries": [
    {
      "id": "sent-001",
      "title": "Query Title",
      "description": "Brief description",
      "sql": "SELECT ...",
      "tags": ["tag1", "tag2"],
      "notes": "Usage notes"
    }
  ]
}
```

## Prerequisites

- SFMC Auth Block (ID 488418) with valid GitHub PAT
- SFMC Execution Engine Block (ID 488419)
- CloudPage in SFMC using the two-block pattern pointing to this repo

## Related

- [SFMC CloudPage Deployment Framework](https://github.com/code2hub/sfmc-cloudpages)
- [dataviews.io](https://dataviews.io)
