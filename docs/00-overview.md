# 00 - System Overview

## Core idea (applies to every doc)

We are building a production-grade e-commerce website for trending shoes, apparel and lifestyle clothing in India.

Example: a limited Nike shoe sells out at Nike because of high demand. Resellers get pairs and list them on their own websites. Our website shows **our price next to the prices on those reseller websites**. Resellers can also **join us and sell on our website**.

## Core rules (apply to every doc)

1. **Do not assume.** Undecided items go under "Open decisions". Design choices not yet approved are marked **Proposed**.
2. Customers buy only on our website. External website prices are for **comparison only**.
3. Every joined-reseller item comes to us for **authentication** before it goes to the customer.
4. The backend is the only authority for price, stock and order state. The browser, scraper and chatbot never decide them.
5. The chatbot can build a cart. Only the customer can confirm and pay, at checkout.
6. Money is stored as integer paise, never as floating point. Times are stored in UTC and shown in IST.

## Confirmed decisions

| Topic | Decision |
|---|---|
| Market | India only, INR, GST |
| Stock | Our own inventory, plus listings from joined resellers |
| External prices | Comparison only |
| Reseller fulfilment | Reseller -> our hub -> authentication -> customer |
| Reseller earnings model | Set per reseller: commission, subscription, or both |
| Scraping sources | Indian reseller websites |
| Price freshness | Hourly or faster for popular products |
| Chatbot | Grok; builds the cart, customer pays at checkout |
| Customer login | Google or phone OTP; verified phone is mandatory, email can be skipped; guests can browse and use cart, login required at checkout ([backend](backend/01-customer-auth.md), [frontend](frontend/01-customer-auth.md)) |
| Scale | 1,000 to 50,000 visitors a day |
| Hosting | One server, Docker Compose |
| Stack | React + TypeScript, Python + FastAPI, Scrapy, PostgreSQL |

## Components

| # | Component | Folder | Doc |
|---|---|---|---|
| 1 | E-commerce website | `frontend/` | [01-ecommerce-website.md](01-ecommerce-website.md) |
| 2 | Backend, admin and reseller app | `backend/`, `database/` | [02-backend.md](02-backend.md) |
| 3 | Scraping pipeline | `scraping/` | [03-scraping-pipeline.md](03-scraping-pipeline.md) |
| 4 | AI chatbot | module inside `backend/`, widget in `frontend/` | [04-ai-chatbot.md](04-ai-chatbot.md) |

## System architecture

```mermaid
flowchart TB
    customer[Customer]
    reseller[Reseller]
    admin[Our team]

    subgraph server[Single server - Docker Compose]
        proxy[Reverse proxy and TLS]
        web[React website, reseller portal, admin]
        api[FastAPI backend and chatbot module]
        worker[Backend worker]
        scheduler[Scheduler]
        scraper[Scraper worker - Scrapy and Playwright]
        redis[(Redis - cache and queues)]
        db[(PostgreSQL)]
    end

    sites[Indian reseller websites]
    grok[Grok API]
    pay[Payment gateway]
    ship[Courier]
    store[(Off-server object storage)]

    customer --> proxy
    reseller --> proxy
    admin --> proxy
    proxy --> web
    proxy --> api
    api --> db
    api --> redis
    api --> grok
    api <--> pay
    scheduler --> redis
    redis --> worker
    redis --> scraper
    worker --> db
    worker --> ship
    scraper --> sites
    scraper --> db
    api --> store
    scraper --> store
    db -. backups .-> store
```

**Proposed: one modular backend, not microservices.** One server and this traffic level do not justify the operational cost of many services. Scraping runs in its own container because it is heavy and must never slow down checkout.

## The three kinds of price

| Kind | Source | Can the customer buy it? |
|---|---|---|
| Our listing | Our inventory | Yes |
| Joined reseller listing | Reseller portal | Yes, through our checkout |
| External offer | Scraping pipeline | No, comparison only |

Listings and external offers live in **separate tables**, so an external offer can never enter a cart. All three point to the same product variant (style code + colour + size).

## Main flow: from price comparison to delivery

```mermaid
sequenceDiagram
    actor C as Customer
    participant W as Website
    participant B as Backend
    participant P as Payment gateway
    participant R as Reseller
    participant H as Our hub

    C->>W: Open product, choose size
    W->>B: Get listings and external offers
    B-->>W: Buyable prices and comparison prices
    C->>W: Checkout
    W->>B: Create order
    B->>B: Recheck price and reserve stock
    B->>P: Create payment
    C->>P: Pay
    P->>B: Signed webhook
    B->>B: Mark order paid
    alt Our inventory
        B->>H: Pick and pack
    else Joined reseller item
        B->>R: Ship item to hub
        R->>H: Item arrives
        H->>H: Authenticate
    end
    alt Item accepted
        H->>C: Ship to customer
    else Authentication failed
        B->>P: Refund
        H->>R: Handle rejected item
    end
```

## Deployment (Docker Compose)

| Container | Role | Public? |
|---|---|---|
| `proxy` | TLS, routing, rate limits | Yes, ports 80/443 only |
| `web` | Website, reseller portal, admin UI | Through proxy |
| `api` | FastAPI, including chatbot | Through proxy |
| `worker` | Email, payouts, courier and order jobs | No |
| `scheduler` | Triggers recurring jobs; exactly one instance | No |
| `scraper` | Scrapy and Playwright, with CPU and memory limits | No |
| `postgres` | Main database, persistent volume | No |
| `redis` | Cache and Celery queues | No |

**Production requirements**

- Separate staging and production environments; secrets kept out of Git.
- CI runs tests, builds versioned images and runs migrations before release. The previous image stays available for rollback.
- Automated encrypted PostgreSQL backups **off the server**, with regular restore tests.
- Health checks, restart policies, central logs, error tracking, and alerts for payment, scraper, disk and backup failures.

**Accepted risk:** one server is a single point of failure. If it goes down, the whole site goes down until it is restored. The first scaling steps are to move PostgreSQL to a managed service, then move the scraper to its own server. Neither needs a redesign.

## Open decisions

| # | Decision | Affects |
|---|---|---|
| 1 | Exact list of reseller websites, and permission to collect from each | Scraping |
| 2 | Payment gateway; whether cash on delivery is offered | Checkout |
| 3 | Courier partner and who pays reseller-to-hub shipping | Fulfilment |
| 4 | Return, cancellation and failed-authentication policy | Orders, payouts |
| 5 | Commission rates, subscription fees and payout schedule | Reseller billing |
| 6 | Production SMS provider for India OTP (no free production tier exists at scale; dev uses fake provider) | Backend |
| 7 | Server-side rendering for Google search (recommended) or a browser-only React app | Website |
| 8 | Server provider, server size, and acceptable downtime and data loss | Deployment |
| 9 | GST, marketplace tax collection and invoicing rules, confirmed by a chartered accountant | Orders, payouts |
| 10 | Grok model and monthly chatbot budget | Chatbot |
