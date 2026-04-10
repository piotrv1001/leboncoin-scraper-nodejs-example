# How to Scrape Leboncoin Listings in Node.js

This example shows how to scrape listings from [Leboncoin](https://www.leboncoin.fr) — France's largest classifieds marketplace — using the [Leboncoin Listings Scraper](https://apify.com/piotrv1001/leboncoin-listings-scraper) actor on Apify. No browser automation or HTML parsing required: just call the actor via the Apify API client and get structured data back.

![Leboncoin scraper results](leboncoin_results.png)

## What this example does

- Calls the Leboncoin Listings Scraper actor with a search query and item limit
- Waits for the actor run to finish
- Fetches results from the Apify dataset
- Prints each listing to the console

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- An [Apify account](https://console.apify.com/sign-up) (free tier works)
- Your [Apify API token](https://console.apify.com/account/integrations)

## Installation

```bash
npm install
```

## Environment setup

Copy `.env.example` to `.env` and add your Apify API token:

```bash
cp .env.example .env
```

Then edit `.env`:

```env
APIFY_TOKEN=your_apify_token_here
```

## Usage

```bash
npm start
```

## Code example

```js
import { ApifyClient } from 'apify-client';
import 'dotenv/config';

// Initialize the ApifyClient with your Apify API token
// Set APIFY_TOKEN in your .env file (copy .env.example to get started)
const client = new ApifyClient({
    token: process.env.APIFY_TOKEN,
});

// Prepare Actor input
const input = {
    "searchQueries": [
        "iPhone 16"
    ],
    "maxItems": 50
};

// Run the Actor and wait for it to finish
const run = await client.actor("piotrv1001/leboncoin-listings-scraper").call(input);

// Fetch and print Actor results from the run's dataset (if any)
console.log('Results from dataset');
console.log(`💾 Check your data here: https://console.apify.com/storage/datasets/${run.defaultDatasetId}`);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
items.forEach((item) => {
    console.dir(item);
});

// 📚 Want to learn more 📖? Go to → https://docs.apify.com/api/client/js/docs
```

## Example output

See [`sample-output.json`](./sample-output.json) for a full example. Each listing includes:

- `listId` — unique listing identifier
- `title` — listing title
- `url` — direct link to the listing on Leboncoin
- `price` / `priceCents` — price in euros and centimes
- `description` — full listing description
- `condition` — item condition (e.g. "Bon état", "Très bon état")
- `categoryId` / `categoryName` — Leboncoin category
- `attributes` — category-specific attributes (e.g. brand, model, storage)
- `images` — array of image URLs in multiple sizes
- `location` — city, zip code, department, region, GPS coordinates
- `seller` — seller name, type (private/pro), ratings, user ID
- `firstPublicationDate` / `lastIndexDate` — listing timestamps
- `shippable` / `shippingTypes` — shipping availability
- `isBoosted` — whether the listing is promoted
- `scrapedAt` — timestamp of when the data was collected

## Use cases

- **Price monitoring** — track prices for specific products across France over time
- **Market research** — analyze supply/demand and pricing trends in any category
- **Lead generation** — find sellers of specific goods for resale or sourcing
- **Real estate insights** — monitor rental and property listings by region
- **Competitive analysis** — benchmark listings against competitors or similar platforms

## Try the actor on Apify

**[Open the Leboncoin Listings Scraper on Apify](https://apify.com/piotrv1001/leboncoin-listings-scraper)**

## Related resources

- [How to Scrape Leboncoin Listings — Full Guide](https://www.falconscrape.com/blog/how-to-scrape-leboncoin-listings)

## License

MIT
