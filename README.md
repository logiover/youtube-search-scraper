# YouTube Search Scraper — Scrape Videos, Channels & Playlists by Keyword (No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/youtube-search-scraper)
[![No API key](https://img.shields.io/badge/No%20API%20key%20%2F%20quota-2ea44f)](https://apify.com/logiover/youtube-search-scraper)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/youtube-search-scraper)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/youtube-search-scraper)

### ▶️ [Run YouTube Search Scraper on Apify](https://apify.com/logiover/youtube-search-scraper)

> 📄 **This is the documentation repo.** The scraper itself runs on the Apify platform — no install, no source code here. **[Open the Actor ▶️](https://apify.com/logiover/youtube-search-scraper)** and try it free.

---

**Scrape YouTube videos, channels and playlists by keyword and export every matching result in bulk.** This **YouTube search scraper** (also a YouTube keyword scraper and video-search exporter) returns full metadata — **title, exact view count, duration, publish time, channel and URL** — with **no login, no cookies and no Google API key**. It supports YouTube's real filters (upload date, duration, result type, sort order), runs many keyword queries at once, and paginates deep into the results, returning **hundreds to thousands of results per query**.

Unlike the official YouTube Data API — which caps at roughly 100 searches per day and requires OAuth and a Google Cloud project — this Actor works as an **unofficial YouTube search API alternative**: no key, no quota, no login. Point it at any keyword and get a clean, structured dataset you can export to CSV, JSON, Excel, JSONL or XML.

## 🏆 Why this YouTube search scraper?

- **Real YouTube filters** — sort by relevance / upload date / view count / rating, plus upload-date and duration chips, matched to YouTube's own result filters.
- **Bulk multi-keyword** — pass a whole list of keywords in one run; each query is scraped separately and tagged in the output.
- **Videos, channels *and* playlists** — one `type` switch changes what you harvest.
- **View counts as real integers** — `viewCount: 54877621`, not the abbreviated `54M`.
- **Deep pagination** — pages to YouTube's result ceiling or your per-query cap.
- **No API quota** — no OAuth, no daily cap, no cookies to manage.

## 📤 What you get / Output fields

Every search result becomes one structured row. Real fields returned by this Actor:

| Field | Description |
|-------|-------------|
| `resultType` | `video`, `channel` or `playlist` |
| `query` | The search query this row came from |
| `videoId` | 11-character YouTube video ID |
| `channelId` | `UC…` channel ID |
| `playlistId` | Playlist ID (playlist results) |
| `title` | Video / channel / playlist title |
| `url` | Canonical YouTube URL |
| `viewCount` | Exact view count as an integer |
| `viewCountText` | Raw view-count label (e.g. `54M views`) |
| `subscriberCount` | Subscriber count as an integer (channels) |
| `subscriberCountText` | Raw subscriber label (channels) |
| `videoCount` | Number of videos (playlists) |
| `publishedTime` | Relative publish time, e.g. `3 years ago` |
| `duration` | Human duration, e.g. `4:12` |
| `durationSeconds` | Duration in seconds |
| `channelTitle` | Owner channel name |
| `descriptionSnippet` | Short description snippet |
| `thumbnail` | Highest-resolution thumbnail URL |
| `badges` | Badge labels, e.g. `CC`, `New`, `4K` |
| `scrapedAt` | ISO timestamp when the row was scraped |

## 💡 Use cases

- **Trend & market research** — pull the top videos for a topic sorted by view count to see what actually wins attention.
- **Content strategy & video SEO** — analyze titles, durations and recency for a keyword you want to rank for on YouTube.
- **Creator & influencer discovery** — search `type: channel` to surface creators in a niche, with subscriber counts.
- **Competitive monitoring** — track the freshest uploads for a keyword using the `uploadDate` filter, on a schedule.
- **Playlist mining** — search `type: playlist` to find curated collections around a topic and their video counts.
- **Dataset building & pipelines** — assemble keyword-based video sets, then feed the `videoId`s into a video-details or comments scraper.
- **Ad & campaign research** — find the highest-performing content around a product, brand or theme.

## 🚀 Quick start

You can run this Actor from the Apify Console (no code) or call it from the CLI, REST API, or the JavaScript / Python clients. **Empty or minimal input already returns results** for a popular default query.

### 1. Apify Console (no code)

1. Open the Actor: **[apify.com/logiover/youtube-search-scraper](https://apify.com/logiover/youtube-search-scraper)**
2. Click **Try for free**.
3. Type one or more keywords in **Search queries** (or leave defaults) and click **Start**.
4. When the run finishes, open the **Output** tab and **Export** to CSV, JSON, Excel, JSONL or XML.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/youtube-search-scraper --input '{
  "searchQueries": ["lofi hip hop", "react tutorial"],
  "type": "video",
  "sortBy": "views",
  "maxResultsPerQuery": 200
}'
```

### 3. API / curl

Run synchronously and get dataset items back in one call:

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~youtube-search-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "searchQueries": ["iphone 17 review"],
    "type": "video",
    "sortBy": "date",
    "uploadDate": "month",
    "maxResultsPerQuery": 100
  }'
```

### 4. JavaScript (apify-client)

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/youtube-search-scraper').call({
  searchQueries: ['home barista', 'specialty coffee'],
  type: 'channel',
  maxResultsPerQuery: 100,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### 5. Python (apify-client)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/youtube-search-scraper").call(run_input={
    "searchQueries": ["lofi hip hop"],
    "type": "video",
    "sortBy": "views",
    "maxResultsPerQuery": 300,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## 📥 Input

Every field is optional — an empty input returns results for a popular default query. Give at least one keyword in `searchQueries` for targeted results. Filters marked *(videos only)* apply when `type` is `video`.

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| `searchQueries` | array | Keywords/phrases to search. Each query is scraped separately and tagged in the output. | *(popular default query)* |
| `type` | string (dropdown) | `video`, `channel`, `playlist`, `movie`, or `any` (mixed). | `video` |
| `sortBy` | string (dropdown) | `relevance`, `date`, `views`, or `rating`. | `relevance` |
| `uploadDate` | string (dropdown) | `any`, `hour`, `today`, `week`, `month`, `year` *(videos only)*. | `any` |
| `duration` | string (dropdown) | `any`, `short` (<4 min), `medium` (4–20 min), `long` (>20 min) *(videos only)*. | `any` |
| `country` | string (dropdown) | Country/region to search from (35 options, e.g. US, GB, DE, IN, BR, JP). | `US` |
| `language` | string (dropdown) | Interface/result language (20 options). | `en` |
| `maxResultsPerQuery` | integer | Hard cap per query. `0` = unlimited (paginates until results stop). | `100` |
| `maxResults` | integer | Global cap across all queries. `0` = unlimited. | `0` |

## 📦 Output sample

One structured row per search result. Trimmed sample record:

```json
{
  "resultType": "video",
  "query": "lofi hip hop",
  "videoId": "n61ULEU7CO0",
  "title": "Best of lofi hip hop 2021 ✨",
  "url": "https://www.youtube.com/watch?v=n61ULEU7CO0",
  "viewCount": 54877621,
  "viewCountText": "54M views",
  "channelTitle": "Lofi Girl",
  "channelId": "UCSJ4gkVC6NrvII8umztf0Ow",
  "publishedTime": "4 years ago",
  "duration": "6:10:58",
  "durationSeconds": 22258,
  "descriptionSnippet": "The best lofi hip hop mix to relax / study to…",
  "thumbnail": "https://i.ytimg.com/vi/n61ULEU7CO0/maxresdefault.jpg",
  "badges": ["CC"],
  "scrapedAt": "2026-07-12T12:00:00.000Z"
}
```

## 🔌 Integrations & automation

Everything the Apify platform offers works with this Actor:

- **Schedules** — run daily/weekly (e.g. `uploadDate: "week"`) to track the freshest videos for your keywords.
- **Webhooks** — fire an HTTP call to your endpoint when a run finishes.
- **Google Sheets / Excel / S3** — push results straight to a spreadsheet or object storage.
- **Zapier, Make, n8n & Pipedream** — route new results into 5,000+ downstream apps via the Apify integrations.
- **Apify API** — trigger runs and pull datasets programmatically from any language.

## 📁 Export formats

CSV · JSON · JSONL · Excel (XLSX) · XML — one click from the dataset, or via the API.

## ❓ FAQ

### Do I need a YouTube API key to scrape search results?
No — no key, no login, and no Google API quota (the official API caps at ~100 searches/day). You only need a free Apify account.

### Is this a YouTube search API alternative?
Yes. It works as an unofficial YouTube search API alternative — you scrape YouTube search results without an API key, login or Google quota, and still get the same filters and pagination as the site.

### How do I scrape YouTube channels or playlists by keyword?
Set `type` to `channel` or `playlist`. Channel results include subscriber counts; playlist results include video counts.

### How do I get the top YouTube videos for a keyword by view count?
Enter your keyword in `searchQueries` and set `sortBy` to `views`. The scraper paginates the results and returns each video with its exact `viewCount` integer for ranking.

### How many results can I get per query?
As many as YouTube exposes — the Actor paginates up to YouTube's per-query ceiling (typically a few hundred to a few thousand) or your `maxResultsPerQuery` cap.

### Can I scrape multiple keywords in one run?
Yes — pass a list in `searchQueries`. Each keyword is scraped separately and tagged in the `query` field so you can split results per keyword.

### How do I export YouTube search results to CSV or Excel?
Run your keywords, then export the dataset to CSV, JSON, JSONL, Excel or XML from the Output tab — or pull it via the Apify API. Every field is included.

### Can I search YouTube from a specific country or language?
Yes — set `country` (35 regions) and `language` (20 languages) to change which regional results and localized labels appear.

### Is it free to try?
Yes — run it on Apify's free tier first. Pricing is pay-per-result; see the Pricing tab on the Actor page for the current rate.

### Is scraping YouTube search legal?
The Actor collects only **public** search-result data. Use it in line with YouTube's Terms of Service and applicable laws such as GDPR.

## 🔗 Related actors

- **[YouTube Video Details Scraper](https://apify.com/logiover/youtube-video-details-scraper)** — hydrate video IDs into exact views, likes, tags and full metadata.
- **[YouTube Channel Scraper](https://apify.com/logiover/youtube-channel-scraper)** — a channel's full video catalog and stats.

👉 Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)**.

---

📄 **Documentation only** — the Actor runs on the Apify platform. ▶️ **Run it: [apify.com/logiover/youtube-search-scraper](https://apify.com/logiover/youtube-search-scraper)**

Licensed under the MIT License. © 2026 logiover.
