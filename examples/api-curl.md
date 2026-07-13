# YouTube Search Scraper — REST API & curl examples

Call the hosted Actor **[logiover/youtube-search-scraper](https://apify.com/logiover/youtube-search-scraper)** over the Apify REST API. Replace `YOUR_TOKEN` with your Apify API token. These examples *call* the Actor — they are not its source code.

## Run synchronously and get dataset items in one request

The simplest pattern — POST an input, get the results back in the response body:

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~youtube-search-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "searchQueries": ["lofi hip hop"],
    "type": "video",
    "sortBy": "views",
    "maxResultsPerQuery": 200
  }'
```

## Get results directly as CSV

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~youtube-search-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "searchQueries": ["specialty coffee"], "type": "channel", "maxResultsPerQuery": 100 }' \
  -o youtube-search.csv
```

## Start an async run (for large jobs)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~youtube-search-scraper/runs?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "searchQueries": ["ai news", "machine learning"],
    "type": "video",
    "sortBy": "date",
    "uploadDate": "week",
    "maxResultsPerQuery": 0
  }'
```

The response includes the run `id` and its `defaultDatasetId`.

## Poll run status

```bash
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_TOKEN"
```

## Fetch dataset items once the run has finished

```bash
# JSON
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_TOKEN&format=json"

# CSV
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_TOKEN&format=csv" -o results.csv

# Excel (XLSX)
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_TOKEN&format=xlsx" -o results.xlsx
```

## Notes

- Actor ID in the API path uses a tilde: `logiover~youtube-search-scraper`.
- `format` can be `json`, `csv`, `xlsx`, `xml`, or `jsonl`.
- Full API reference: <https://docs.apify.com/api/v2>

See also: [cli.md](cli.md) · [javascript.md](javascript.md) · [python.md](python.md)
