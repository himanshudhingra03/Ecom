# 03 - Scraping Pipeline

> Follows the core idea and core rules in [00-overview.md](00-overview.md).

## Purpose

Collect product prices and size availability from Indian reseller websites, match them to our catalog, and give the website fresh comparison prices.

## Suggested stack

| Need | Tool | Why |
|---|---|---|
| Crawling | Scrapy | Built-in throttling, retries and pipelines |
| JavaScript pages | scrapy-playwright | Opens a browser only where needed; browsers use far more memory |
| Scheduling and queue | Celery + Redis | Already used by the backend |
| Validation | Pydantic | Rejects broken data before it is saved |
| Raw data | Compressed files in object storage | Allows reprocessing without scraping again |
| Clean data | PostgreSQL | Same database as the backend |

Airflow and Kafka are not recommended now: they add load and maintenance to one server without solving a current problem.

Each Celery job starts Scrapy in a **separate process**, because Scrapy's event loop cannot be restarted inside a long-running worker.

## Choose the data source in this order

1. Official API, affiliate feed or a data agreement with the website.
2. Structured data that the site publishes for public use, such as product feeds or JSON-LD.
3. HTML page with plain Scrapy.
4. Browser page with Playwright.

## Pipeline

```mermaid
flowchart LR
    sched[Scheduler] --> queue[(Redis queue)]
    queue --> spider[Spider for one website]
    spider --> raw[(Raw storage)]
    spider --> validate[Validate]
    validate -->|bad| reject[Rejected items and alert]
    validate -->|good| normalize[Normalise price, size, brand]
    normalize --> match{Match product}
    match -->|exact style code| save[(External offers and price history)]
    match -->|uncertain| review[Admin review]
    match -->|not in catalog| candidate[New product candidate]
    review --> save
    save --> cache[Clear cached prices]
```

There is one spider per website, and all spiders return the same item:

| Field | Example |
|---|---|
| `source` | `example-reseller` |
| `url` | Product page URL |
| `title`, `brand` | As shown on the site |
| `style_code` | `DZ5485-612`, if available |
| `size`, `size_system` | `9`, `UK` |
| `price_paise` | `1899900` |
| `in_stock` | `true` |
| `condition` | `new` |
| `scraped_at` | UTC time |

## Product matching

Wrong matches show customers wrong prices, so an uncertain match is never published automatically.

1. Same brand and exact style code: match automatically.
2. No style code: suggest matches from brand, title and colour, then an admin decides.
3. Approved matches are remembered for that URL.
4. Sizes are converted with **brand-specific** charts. If the size system is unknown, do not show the offer for a size.

## Freshness

Hourly for popular products is confirmed. The other values are **Proposed**.

| Tier | Products | Check every | Hide the price after |
|---|---|---|---|
| Popular | Most viewed, or pinned by admin | 60 minutes or faster | 3 hours |
| Normal | Other active products | 6 hours | 24 hours |
| Discovery | Category pages for new products | 24 hours | Not shown |

A failed check never updates the "last checked" time and never marks a product as out of stock.

## Reliability

- Per-website limits for speed and concurrency; slow down on `429` and `503` responses.
- Stop a website's spider after repeated failures, and alert us.
- A lock prevents two runs of the same job. Saving the same result twice is safe.
- Hold extreme price changes for review instead of publishing them.
- Alert when item count or filled fields drop suddenly. This usually means the site changed its layout.
- Test each spider against saved sample pages.
- An admin can switch off any website immediately and hide its offers.

## Isolation

The scraper has its own container, CPU and memory limits, and a database user that can write only to scraping tables. It cannot read customers, orders or payments.

## Legal and ethical rules

- Record a review of each website's terms and `robots.txt` before enabling it. Get legal advice where unclear.
- Do not bypass logins, CAPTCHAs or blocks. If a site blocks us, ask for access or drop it.
- Collect product facts only, with no personal data.
- Do not republish scraped photos or descriptions; use our own or licensed content.
- Name the source and check time beside each price.

## Open decisions

- **Exact website list.** This blocks spider work: each site needs a technical and terms review.
- How many products to track. This sets server load and request volume.
- How long to keep raw data and price history.
- Whether new product candidates need admin approval (recommended: yes).
