[Cms Dialysis Facility API](https://apify.com/jeeves_is_my_copilot/cms-dialysis-facility-api?fpr=data)

[![Apify Actor](https://apify.com/actor-badge?actor=jeeves_is_my_copilot/cms-dialysis-facility-api)](https://apify.com/jeeves_is_my_copilot/cms-dialysis-facility-api)

Fetches CMS Dialysis Facility Compare data from the Provider Data Catalog (dataset `23ew-n7w9`).

## Example input

```
{
  "queries": ["TX"],
  "searchBy": "state",
  "limit": 50
}
```

Or by facility name:

```
{
  "queries": ["DaVita"],
  "searchBy": "name",
  "limit": 25
}
```

## Example output

```
{
  "source": "cms_dialysis",
  "query": "TX",
  "recordType": "dialysis_facility",
  "title": "CHILDREN'S MEMORIAL HERMANN DIALYSIS",
  "identifier": "452610",
  "date": "2023-01-01",
  "url": "https://www.medicare.gov/care-compare/details/dialysis-facility/452610",
  "summary": "6411 FANNIN ST, Houston | State: TX | 5-Star: 4 | Network: 14"
}
```

## Pricing

This actor is charged per dataset item at **$0.002/item**.

| Items returned | Estimated cost |
| --- | --- |
| 100 items | ~$0.20 |
| 1,000 items | ~$2.00 |
| 5,000 items | ~$10.00 |

## Limitations

- **API Rate Limits:** Query rates may be restricted by upstream agency APIs
- **Data Freshness:** Information is refreshed on agency schedules; check source for update frequency
- **Historical Depth:** Available records depend on agency archive policies

## Notes

- Dataset ID: `23ew-n7w9` (Dialysis Facility Compare).
- Five-star ratings included when available.
- No auth required.

## Best for

- Teams needing cms dialysis facility api data in normalized JSON format.

## Input

See `.actor/input_schema.json` for full input fields.

## Output

Returns normalized dataset items with source/query/title/date/url/summary fields.