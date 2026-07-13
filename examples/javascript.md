# YouTube Search Scraper — JavaScript / Node.js examples

Drive the hosted Actor **[logiover/youtube-search-scraper](https://apify.com/logiover/youtube-search-scraper)** with the official [`apify-client`](https://www.npmjs.com/package/apify-client) for JavaScript. This is client code that *calls* the Actor — not the Actor's source.

## Install

```bash
npm install apify-client
```

## Run and read results

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/youtube-search-scraper').call({
  searchQueries: ['lofi hip hop'],
  type: 'video',
  sortBy: 'views',
  maxResultsPerQuery: 200,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Got ${items.length} results`);
for (const r of items) {
  console.log(r.viewCount, '—', r.title, '—', r.url);
}
```

## Multi-keyword channel discovery

```js
const run = await client.actor('logiover/youtube-search-scraper').call({
  searchQueries: ['home barista', 'specialty coffee', 'espresso review'],
  type: 'channel',
  maxResultsPerQuery: 100,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
const channels = items.map((c) => ({
  channel: c.channelTitle,
  subscribers: c.subscriberCount,
  url: c.url,
}));
console.table(channels);
```

## Freshest uploads for a keyword

```js
const run = await client.actor('logiover/youtube-search-scraper').call({
  searchQueries: ['iphone 17 review'],
  type: 'video',
  sortBy: 'date',
  uploadDate: 'month',
  maxResultsPerQuery: 100,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.map((v) => `${v.publishedTime} — ${v.title}`).join('\n'));
```

## Export the dataset to a local CSV

```js
import { writeFileSync } from 'node:fs';

const run = await client.actor('logiover/youtube-search-scraper').call({
  searchQueries: ['react tutorial'],
  maxResultsPerQuery: 300,
});

const csv = await client.dataset(run.defaultDatasetId).downloadItems('csv');
writeFileSync('youtube-search.csv', csv);
```

See also: [cli.md](cli.md) · [api-curl.md](api-curl.md) · [python.md](python.md)
