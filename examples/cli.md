# YouTube Search Scraper — Apify CLI examples

Client-side usage of the hosted Actor **[logiover/youtube-search-scraper](https://apify.com/logiover/youtube-search-scraper)** via the Apify CLI. Nothing here is Actor source code — these commands *call* the Actor on Apify.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your Apify API token (from Apify Console → Settings → Integrations)
```

## Run with a keyword

```bash
apify call logiover/youtube-search-scraper --input '{
  "searchQueries": ["lofi hip hop"],
  "type": "video",
  "sortBy": "views",
  "maxResultsPerQuery": 200
}'
```

## Freshest uploads this month, newest first

```bash
apify call logiover/youtube-search-scraper --input '{
  "searchQueries": ["iphone 17 review", "pixel 10 review"],
  "type": "video",
  "sortBy": "date",
  "uploadDate": "month",
  "maxResultsPerQuery": 100
}'
```

## Discover channels in a niche

```bash
apify call logiover/youtube-search-scraper --input '{
  "searchQueries": ["home barista", "specialty coffee"],
  "type": "channel",
  "maxResultsPerQuery": 100
}'
```

## Search from another country / language

```bash
apify call logiover/youtube-search-scraper --input '{
  "searchQueries": ["música relajante"],
  "country": "MX",
  "language": "es",
  "maxResultsPerQuery": 150
}'
```

## Save the run input to a file

```bash
cat > input.json <<'JSON'
{
  "searchQueries": ["react tutorial", "vue tutorial", "svelte tutorial"],
  "type": "video",
  "sortBy": "relevance",
  "maxResultsPerQuery": 250
}
JSON

apify call logiover/youtube-search-scraper --input-file input.json
```

## Export the dataset from the last run

```bash
apify runs:info   # find the datasetId of your run
apify datasets:get-items <datasetId> --format csv > youtube-search.csv
apify datasets:get-items <datasetId> --format json > youtube-search.json
```

See also: [api-curl.md](api-curl.md) · [javascript.md](javascript.md) · [python.md](python.md)
