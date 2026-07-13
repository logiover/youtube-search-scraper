# YouTube Search Scraper — Python examples

Drive the hosted Actor **[logiover/youtube-search-scraper](https://apify.com/logiover/youtube-search-scraper)** with the official [`apify-client`](https://pypi.org/project/apify-client/) for Python. This is client code that *calls* the Actor — not the Actor's source.

## Install

```bash
pip install apify-client
```

## Run and read results

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/youtube-search-scraper").call(run_input={
    "searchQueries": ["lofi hip hop"],
    "type": "video",
    "sortBy": "views",
    "maxResultsPerQuery": 200,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["viewCount"], "—", item["title"], "—", item["url"])
```

## Multi-keyword channel discovery

```python
run = client.actor("logiover/youtube-search-scraper").call(run_input={
    "searchQueries": ["home barista", "specialty coffee"],
    "type": "channel",
    "maxResultsPerQuery": 100,
})

for c in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(f"{c['channelTitle']}: {c.get('subscriberCount')} subs — {c['url']}")
```

## Freshest uploads for a keyword

```python
run = client.actor("logiover/youtube-search-scraper").call(run_input={
    "searchQueries": ["iphone 17 review"],
    "type": "video",
    "sortBy": "date",
    "uploadDate": "month",
    "maxResultsPerQuery": 100,
})

for v in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(v["publishedTime"], "—", v["title"])
```

## Load results into pandas

```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/youtube-search-scraper").call(run_input={
    "searchQueries": ["react tutorial"],
    "maxResultsPerQuery": 300,
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
df = pd.DataFrame(items)
df.to_csv("youtube-search.csv", index=False)
print(df[["title", "viewCount", "channelTitle"]].head())
```

See also: [cli.md](cli.md) · [api-curl.md](api-curl.md) · [javascript.md](javascript.md)
