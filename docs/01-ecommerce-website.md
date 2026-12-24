# 01 - E-commerce Website

> Follows the core idea and core rules in [00-overview.md](00-overview.md).

## Purpose

Let customers find trending products, compare our price with other websites, and buy from us. The same frontend codebase also contains the reseller portal and the admin area.

## Three areas, one codebase (Proposed)

```mermaid
flowchart LR
    subgraph frontend[React and TypeScript]
        shop[Shop]
        portal[Reseller portal]
        adminui[Admin]
        shared[Shared UI and generated API client]
    end
    shop --> shared
    portal --> shared
    adminui --> shared
    shared --> api[FastAPI backend]
```

Portal and admin code loads separately, so shoppers do not download it. Hiding a page is not security: the backend checks the role on every request.

## Pages

| Area | Pages |
|---|---|
| Shop | Home, category, search, product, cart, checkout, order tracking, account |
| Reseller portal | Application, listings, stock, orders to ship, authentication results, payouts, plan |
| Admin | Catalog, own inventory, resellers, orders, authentication queue, product match review, scraper health, payouts |

## Product page

This is the most important page. After the customer chooses a size, it shows:

1. **Buy from us:** our listing and joined reseller listings, with price and availability. These have an "Add to cart" button.
2. **Prices on other websites:** website name, price, size availability and "checked X minutes ago". These have **no buy button**.

Rules:

- Compare the same style code, colour, size and condition only.
- Show the time of the last successful check. Hide offers that are too old (limits in [03-scraping-pipeline.md](03-scraping-pipeline.md)).
- Show whether shipping is included, or say it is unknown.
- Never claim "lowest price" unless current data supports it.
- If comparison data is unavailable, the page and checkout still work.

## Checkout

```mermaid
flowchart LR
    cart[Cart] --> address[Address]
    address --> review[Backend rechecks price and stock]
    review -->|changed| confirm[Customer accepts change]
    review -->|same| pay[Payment]
    confirm --> pay
    pay --> pending[Confirming payment]
    pending -->|verified webhook| done[Order confirmed]
    pending -->|failed| retry[Retry or cancel]
```

The browser returning from the payment page does **not** prove payment. The website waits for the backend to confirm it.

## Technical design (Proposed)

| Need | Choice |
|---|---|
| Server data | TanStack Query |
| API types | TypeScript client generated from FastAPI's OpenAPI schema |
| Forms | React Hook Form with Zod |
| Login session | Secure, HTTP-only cookies with CSRF protection; no tokens in local storage |
| Tests | Vitest for units, Playwright for browse-to-checkout |

**Search visibility:** product pages need to appear in Google. A browser-only React app makes this less reliable, so server-side rendering is recommended. It is still React and TypeScript, but the `web` container then runs Node.js instead of only serving files. This is open decision 7.

## Quality requirements

- Mobile first, usable by keyboard and screen reader.
- Optimised, lazy-loaded product images.
- Product metadata and structured data for our buyable listings only.
- Clear loading, empty, out-of-stock and error states.

## Open decisions

- Server-side rendering or browser-only.
- Login method and guest checkout.
- Brand name, visual design and languages.
- Whether customers see the reseller's name on a joined reseller listing.
