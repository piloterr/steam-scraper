<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=steam-scraper"><img src="images/banner.png" alt="Steam Scraper API by Piloterr – scrape Steam data as JSON" width="100%"></a>
</p>

# Steam Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=steam-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Steam Scraper API** lets you extract public data from Steam as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Steam Product API** — Get a Steam game page from its app id or store URL: title, image, price, currency, discount and other editions, to track prices by country.
- **Steam Search API** — Search the Steam store by keyword or search URL and get game cards with title, app id, image, price, discount and currency, page by page.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Steam Product API](#steam-product-api) | `/v2/steam/product` | 100 | Get a Steam game page from its app id or store URL |
| [Steam Search API](#steam-search-api) | `/v2/steam/search` | 100 | Search the Steam store by keyword or search URL and get game cards with title, app id, image, price, discount and currency, page by page. |

## Table of contents

- [How it works](#how-it-works)
- [Steam Product API](#steam-product-api)
- [Steam Search API](#steam-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=steam-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Steam Product API

Get a Steam game page from its app id or store URL: title, image, price, currency, discount and other editions, to track prices by country.

`GET | POST https://api.piloterr.com/v2/steam/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Numeric app id or a store.steampowered.com app URL. |
| `cc` | string | — | Optional two-letter country code. The store prices in the currency of that country. |
| `return_page_source` | boolean | — | Return the page HTML in result instead of the parsed product. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/steam/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "1245620",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type SteamProduct = {
  url?: string;
  image?: string;
  price?: number;
  title?: string;
  app_id?: number;
  currency?: string;
  editions?: {
    name?: string;
    price?: number;
    currency?: string;
    package_id?: number;
    price_display?: string;
  }[];
  price_display?: string;
  compare_at_price?: number;
  compare_at_price_display?: string;
};

const params = new URLSearchParams({
  "query": "1245620",
});

const response = await fetch(`https://api.piloterr.com/v2/steam/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as SteamProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/steam/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "1245620"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://store.steampowered.com/app/1245620/ELDEN_RING/",
  "image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1245620/header.jpg?t=1790290043",
  "price": 38.99,
  "title": "ELDEN RING",
  "app_id": 1245620,
  "currency": "EUR",
  "editions": [
    {
      "name": "ELDEN RING Shadow of the Erdtree Edition",
      "price": 79.99,
      "currency": "EUR",
      "package_id": 1010505,
      "price_display": "79,99€"
    },
    {
      "name": "ELDEN RING Shadow of the Erdtree Deluxe Edition",
      "price": 99.99,
      "currency": "EUR",
      "package_id": 1010506,
      "price_display": "99,99€"
    }
  ],
  "price_display": "38,99€",
  "compare_at_price": 59.99,
  "compare_at_price_display": "59,99€"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string | Canonical store URL of the app. |
| `image` | string | Header image URL. |
| `price` | number | Selling price of the base edition. |
| `title` | string | Name of the app on its store page. |
| `app_id` | integer | Steam app id. |
| `currency` | string | Currency code of the price. |
| `editions[]` | object[] | Other priced packages of the page: name, package_id, price, price_display, currency, and the crossed price when shown. |
| `editions[].name` | string |  |
| `editions[].price` | number |  |
| `editions[].currency` | string |  |
| `editions[].package_id` | integer |  |
| `editions[].price_display` | string |  |
| `price_display` | string | Price text as printed by the store. |
| `compare_at_price` | number | Crossed previous price, only when the store shows a discount. |
| `compare_at_price_display` | string | Crossed previous price as printed, only with a discount. |

## Steam Search API

Search the Steam store by keyword or search URL and get game cards with title, app id, image, price, discount and currency, page by page.

`GET | POST https://api.piloterr.com/v2/steam/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or a store.steampowered.com search URL. |
| `cc` | string | — | Optional two-letter country code. The store prices in the currency of that country. |
| `return_page_source` | boolean | — | Return the page HTML in result instead of the parsed JSON. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/steam/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "elden ring",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type SteamSearch = {
  results?: {
    url?: string;
    image?: string;
    price?: number;
    title?: string;
    app_id?: number;
    currency?: string;
    price_display?: string;
    compare_at_price?: number;
    compare_at_price_display?: string;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "elden ring",
});

const response = await fetch(`https://api.piloterr.com/v2/steam/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as SteamSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/steam/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "elden ring"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://store.steampowered.com/app/1245620/ELDEN_RING/",
      "image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1245620/capsule_231x87.jpg?t=1790290043",
      "price": 38.99,
      "title": "ELDEN RING",
      "app_id": 1245620,
      "currency": "EUR",
      "price_display": "38,99€",
      "compare_at_price": 59.99,
      "compare_at_price_display": "59,99€"
    },
    {
      "url": "https://store.steampowered.com/app/2622380/ELDEN_RING_NIGHTREIGN/",
      "image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2622380/8ebc4260af27bc55ba8b88982fd7eb7f970d43c9/capsule_231x87.jpg?t=…",
      "price": 27.99,
      "title": "ELDEN RING NIGHTREIGN",
      "app_id": 2622380,
      "currency": "EUR",
      "price_display": "27,99€",
      "compare_at_price": 39.99,
      "compare_at_price_display": "39,99€"
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 47,
    "total_pages": 1,
    "total_results": 47
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Result cards: title, url, image, app_id, price, price_display, currency, and the crossed price for a discount. |
| `results[].url` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].title` | string |  |
| `results[].app_id` | integer |  |
| `results[].currency` | string |  |
| `results[].price_display` | string |  |
| `results[].compare_at_price` | number |  |
| `results[].compare_at_price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next (URL of the following page or null). |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Steam plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=steam-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Steam?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/steam/product` **100**, `/v2/steam/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=steam-scraper) for plans.

### What data does the Steam API return?

Each endpoint returns structured JSON: **Steam Product** — `url`, `image`, `price`, `title`, `app_id`, `currency`; **Steam Search** — `results[]`, `results[].url`, `results[].image`, `results[].price`, `results[].title`, `results[].app_id`.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=steam-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=steam-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=steam-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=steam-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Steam is a trademark of its respective owner. This repository is not affiliated with or endorsed by Steam. Examples are released under the MIT license.</sub>
