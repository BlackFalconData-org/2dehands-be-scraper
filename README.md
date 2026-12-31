# 2dehands Scraper

Extract listings from [2dehands](https://2dehands.be) and 2ememain.be, the Belgian classifieds site in Dutch and French. Search by keyword, category or postcode, and get title, price, city, seller type and photos. Track new and changed listings across runs.

**[2dehands Scraper on Apify →](https://apify.com/blackfalcondata/2dehands-be-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by category, and more.

**Detail enrichment** — Add the seller's complete description, which search results cut short.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Optionally include unchanged and expired listings as well as new and changed ones. Skip listings that are posted again under a new ID.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Limit the description length per listing to reduce output size.

**Result cap** — Choose how many listings to return. Set to 0 for as many as are available.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Use consistent field names to compare listings across runs.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from 2dehands on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from 2dehands.

**Change monitoring**
Use incremental mode to monitor new and changed listings across scheduled runs.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "bmw",
  "category": "91",
  "maxResults": 100
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Listing search keywords, e.g. "bmw", "racefiets", "iphone 15". Use a JSON array for several searches in one run, e.g. ["bmw","audi"]. Optional when a category is chosen. Required if no category and no startUrls are provided. |
| `category` | enum | — | Limit the search to one top-level category, e.g. Auto's. With a category and no search term, the whole category is returned. Leave empty to search all categories. |
| `location` | string | — | Belgian postcode to search around, e.g. "2000" (Antwerp) or "9000" (Ghent). Leave empty to search all of Belgium. Only 4-digit postcodes are accepted; the search radius defaults to 10 km when a postcode is given (see Search Radius). This marketplace filters by postcode — city names and coordinates are not accepted. |
| `maxResults` | integer | `100` | Maximum total results (0 = unlimited). Large searches are read completely, not just the first few thousand. |
| `startUrls` | array | `[]` | Paste raw search URLs from 2dehands.be or 2ememain.be (same listings, Dutch or French site). Each URL becomes its own search task; results are merged and deduped by listing ID across all URLs. When provided, startUrls REPLACE the query/location fields (each supported URL becomes one task; unsupported URLs are skipped, and if none is supported the run stops with an input error). |
| `descriptionMaxLength` | integer | `0` | Truncate description to N chars. 0 = no truncation. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Compare against previous run state. stateKey is optional — defaults to a value derived from search inputs (queries, locations, startUrls, country) so different filter sets never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search universe. Leave empty to auto-generate from search inputs. |
| `skipReposts` | boolean | `false` | When incremental, skip listings whose content matches an expired listing from a prior run (cross-run duplicate detection). |
| `emitUnchanged` | boolean | `false` | When incremental mode is on, also emit listings whose content has not changed since the last run. |
| `emitExpired` | boolean | `false` | When incremental mode is on, also emit listings that were seen before but are no longer found. On a search with more than one page of results, a listing is reported once it is missing in two complete runs in a row. |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED listings. Has no effect outside incremental mode. |
| `notificationLimit` | integer | `5` | Maximum number of listings included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results (including any contact details). Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |
| `includeDetails` | boolean | `false` | Get the seller's complete description (search results cut it at about 270 characters). Also fills descriptionHtml with the original formatting. Slower. |
| `descriptionFormat` | enum | `"all"` | Choose which representation of the listing description to include. `all` keeps every variant; the others keep only the selected one. |
| `radiusKm` | integer | — | Search radius in kilometres around the postcode. Only used together with a postcode; defaults to 10 km when a postcode is given. |

---

## Output fields

The full schema lists 51 fields. Output depends on your settings and the data available for each listing.

- `input`
- `site`
- `position`
- `listingId`
- `url`
- `portalUrl`
- `title`
- `description`
- `category`
- `subcategory`
- `categoryId`
- `price`
- `priceType`
- `currency`
- `condition`
- `delivery`
- `attributes`
- `city`
- `sellerType`
- `listedOn`
- `isAdmarkt`
- `isTopAd`
- `isUrgent`
- `isReserved`
- `hasVideo`
- `image`
- `images`
- `status`
- `scrapedAt`
- `listingKey`
- `country`
- `latitude`
- `longitude`
- `sellerId`
- `sellerName`
- `sellerVerified`
- `make`
- `model`
- `year`
- `mileageKm`
- `fuelType`
- `transmission`
- `body`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `source`
- `contentHash`
- `changeType`
- `descriptionHtml`
- `descriptionMarkdown`

---

## Sample output

One object per listing. Example record:

```json
{
  "input": "bmw",
  "site": "2dehands.be",
  "position": 1,
  "listingId": "63de0bd808acd13c03d35f85c29b1948c859c2af1cda259cc073160de9e9db0b",
  "url": "https://www.2dehands.be/v/auto-s/bmw/m2453646187-bmw-118i",
  "portalUrl": "https://www.2dehands.be/v/auto-s/bmw/m2453646187-bmw-118i",
  "title": "Bmw 118i",
  "description": "Mooie bmw 118i, 1ste eigenaar, m pakket, automaat, weinig km, top conditie",
  "category": "cars",
  "subcategory": "automotive",
  "categoryId": 96,
  "price": 25000
}
```

*Truncated — this record has 49 fields. See Output fields for the complete list.*

**[Try 2dehands Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/2dehands-be-scraper?fpr=1h3gvi)**

---

## Pricing

The table below lists the chargeable events.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.01 |
| Result | $0.0009 |

See the [actor on Apify](https://apify.com/blackfalcondata/2dehands-be-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape 2dehands?**
Use this actor on Apify to extract structured data from 2dehands.be. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get 2dehands data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape 2dehands?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check 2dehands's terms of service for your specific use case.

**How much does it cost?**
Check the pricing table and the current Store listing for all applicable charges, including any start fee.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be included too.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [Marktplaats Scraper](https://apify.com/blackfalcondata/marktplaats-nl-scraper?fpr=1h3gvi) — The Netherlands' marktplaats.nl classifieds
- [DBA Listings Scraper](https://apify.com/blackfalcondata/dba-listings-scraper?fpr=1h3gvi) — Denmark's largest classifieds marketplace
- [FINN.no Torget Scraper](https://apify.com/blackfalcondata/finn-torget-scraper?fpr=1h3gvi) — Norway's largest classifieds marketplace
- [Facebook Marketplace Scraper](https://apify.com/blackfalcondata/facebook-marketplace-scraper?fpr=1h3gvi) — Facebook Marketplace listings by keyword, category and location
- [Wallapop Scraper](https://apify.com/blackfalcondata/wallapop-scraper?fpr=1h3gvi) — Spain's Wallapop second-hand listings, cars and sellers
- [OLX Scraper](https://apify.com/blackfalcondata/olx-car-scraper?fpr=1h3gvi) — OLX classifieds and car listings from seven countries

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [2dehands Scraper](https://apify.com/blackfalcondata/2dehands-be-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026-12*
