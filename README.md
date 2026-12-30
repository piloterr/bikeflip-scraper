<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=bikeflip-scraper"><img src="images/banner.png" alt="Bikeflip Scraper API by Piloterr – scrape Bikeflip data as JSON" width="100%"></a>
</p>

# Bikeflip Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=bikeflip-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Bikeflip Scraper API** lets you extract public data from Bikeflip as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Bikeflip Ad API** — Read one used bike ad on Bikeflip: price, brand, model, size, condition, city, photos and description as JSON.
- **Bikeflip Search API** — Search used bikes on Bikeflip by brand, discipline or search URL and get price, size, year and condition.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Bikeflip Ad API](#bikeflip-ad-api) | `/v2/bikeflip/ad` | 100 | Read one used bike ad on Bikeflip |
| [Bikeflip Search API](#bikeflip-search-api) | `/v2/bikeflip/search` | 100 | Search used bikes on Bikeflip by brand, discipline or search URL and get price, size, year and condition. |

## Table of contents

- [How it works](#how-it-works)
- [Bikeflip Ad API](#bikeflip-ad-api)
- [Bikeflip Search API](#bikeflip-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=bikeflip-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Bikeflip Ad API

Read one used bike ad on Bikeflip: price, brand, model, size, condition, city, photos and description as JSON.

`GET | POST https://api.piloterr.com/v2/bikeflip/ad` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL of one ad on bikeflip.com, ending in /bikes/ and the ad number. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/bikeflip/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.bikeflip.com/bikes/340015",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type BikeflipAd = {
  id?: string;
  url?: string;
  name?: string;
  size?: string;
  year?: number;
  brand?: string;
  color?: string;
  image?: string;
  model?: string;
  price?: number;
  images?: string[];
  currency?: string;
  location?: string;
  condition?: string;
  discipline?: string;
  wheel_size?: string;
  description?: string;
  seller_name?: string;
  price_display?: string;
  frame_material?: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.bikeflip.com/bikes/340015",
});

const response = await fetch(`https://api.piloterr.com/v2/bikeflip/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as BikeflipAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/bikeflip/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.bikeflip.com/bikes/340015"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "340015",
  "url": "https://www.bikeflip.com/bikes/340015",
  "name": "Canyon Roadlite:ON 7 Shimano Deore XT 2022",
  "size": "L",
  "year": 2022,
  "brand": "Canyon",
  "color": "Grey",
  "image": "https://api.bikeflip.com/storage/4429601/responsive-images/IMG_3111___optimized-bike-ad-images_800_600.jpg",
  "model": "Roadlite:ON 7 Shimano Deore XT",
  "price": 1899,
  "images": [
    "https://api.bikeflip.com/storage/4429601/responsive-images/IMG_3111___optimized-bike-ad-images_800_600.jpg",
    "https://api.bikeflip.com/storage/4429600/responsive-images/IMG_3112___optimized-bike-ad-images_800_600.jpg"
  ],
  "currency": "EUR",
  "location": "Boxmeer, NL",
  "condition": "Refurbished",
  "discipline": "E-Urban & E-Trekking",
  "wheel_size": "28\" (700c)",
  "description": "This bike has been professionally and expertly refurbished with more than 47 checkpoints and comes with a 15 month warranty. bike is deli…",
  "seller_name": "example",
  "price_display": "1.899 €",
  "frame_material": null
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Ad number. |
| `url` | string | Ad URL. |
| `name` | string | Brand, model and year. |
| `size` | string | Frame size. |
| `year` | integer | Model year. |
| `brand` | string | Bike brand. |
| `color` | string | Colour. |
| `image` | string | First photo URL. |
| `model` | string | Bike model. |
| `price` | integer | Asking price. |
| `images` | string[] | All photo URLs. |
| `currency` | string | EUR. |
| `location` | string | City and country code. |
| `condition` | string | Condition label. |
| `discipline` | string | Riding discipline. |
| `wheel_size` | string | Wheel size. |
| `description` | string | Ad text. |
| `seller_name` | string | Seller name shown on the ad. |
| `price_display` | string | Price with the euro sign. |
| `frame_material` | null | Frame material. |

## Bikeflip Search API

Search used bikes on Bikeflip by brand, discipline or search URL and get price, size, year and condition.

`GET | POST https://api.piloterr.com/v2/bikeflip/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Brand or discipline name, or a bikeflip.com search URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/bikeflip/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "trek",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type BikeflipSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    size?: string;
    year?: number;
    brand?: string;
    image?: string;
    model?: string;
    price?: number;
    currency?: string;
    condition?: string;
    discipline?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "trek",
});

const response = await fetch(`https://api.piloterr.com/v2/bikeflip/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as BikeflipSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/bikeflip/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "trek"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "339567",
      "url": "https://www.bikeflip.com/bikes/339567",
      "name": "Canyon Spectral AL 5.0 2021",
      "size": "M",
      "year": 2021,
      "brand": "Canyon",
      "image": "https://api.bikeflip.com/storage/4426205/responsive-images/upload_48279a05-3dd0-4b08-93e6-dbcfb7cdb8bb___optimized-bike-ad-images_800_106…",
      "model": "Spectral AL 5.0",
      "price": 1000,
      "currency": "EUR",
      "condition": "Fair",
      "discipline": "Trail/All-Mountain",
      "price_display": "1.000 €"
    },
    {
      "id": "335423",
      "url": "https://www.bikeflip.com/bikes/335423",
      "name": "Canyon Spectral CF 7.0 2019",
      "size": "M",
      "year": 2019,
      "brand": "Canyon",
      "image": "https://api.bikeflip.com/storage/4392694/responsive-images/upload_2a244d61-2000-4ca7-b292-4b2f061f7d45___optimized-bike-ad-images_800_600…",
      "model": "Spectral CF 7.0",
      "price": 1100,
      "currency": "EUR",
      "condition": "Good",
      "discipline": "Enduro",
      "price_display": "1.100 €"
    }
  ],
  "pagination": {
    "next": "https://www.bikeflip.com/search/bikes/canyon/spectral?page=2",
    "page": 1,
    "per_page": 28,
    "total_pages": 2,
    "total_results": 56
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Listings with id, name, url, price, price_display, currency, brand, model, year, condition, size, discipline and image |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].size` | string |  |
| `results[].year` | integer |  |
| `results[].brand` | string |  |
| `results[].image` | string |  |
| `results[].model` | string |  |
| `results[].price` | integer |  |
| `results[].currency` | string |  |
| `results[].condition` | string |  |
| `results[].discipline` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Bikeflip plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=bikeflip-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Bikeflip?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/bikeflip/ad` **100**, `/v2/bikeflip/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=bikeflip-scraper) for plans.

### What data does the Bikeflip API return?

Each endpoint returns structured JSON: **Bikeflip Ad** — `id`, `url`, `name`, `size`, `year`, `brand`; **Bikeflip Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].size`, `results[].year`.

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

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=bikeflip-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=bikeflip-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=bikeflip-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=bikeflip-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Bikeflip is a trademark of its respective owner. This repository is not affiliated with or endorsed by Bikeflip. Examples are released under the MIT license.</sub>
