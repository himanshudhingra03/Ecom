# 02 - Backend, Admin and Reseller App

> Follows the core idea and core rules in [00-overview.md](00-overview.md).

## Purpose

One FastAPI application serves customers, resellers, our team and the chatbot. It owns every business rule.

## Modules

```mermaid
flowchart TB
    subgraph api[FastAPI application]
        auth[Auth and roles]
        catalog[Catalog and search]
        pricing[Price comparison]
        listings[Listings and inventory]
        orders[Cart and orders]
        payments[Payments and refunds]
        resellers[Resellers and plans]
        hub[Hub and authentication]
        ledger[Ledger and payouts]
        chat[Chatbot]
    end
    db[(PostgreSQL)]
    redis[(Redis)]
    api --> db
    api --> redis
    redis --> worker[Celery worker]
    worker --> db
```

Each module has routes, a service layer and data access. Modules call each other's services, not each other's tables.

**Proposed libraries:** SQLAlchemy 2, Alembic, Pydantic, Celery, pytest. Search starts with PostgreSQL full-text and trigram search; add a search engine only if measurements show a need.

## Roles

| Role | Access |
|---|---|
| Customer | Own cart, orders and account |
| Reseller | Own listings, orders and payouts only |
| Authenticator | Authentication queue |
| Admin | Full operations; sensitive actions are recorded in an audit log |

Customers log in with Google or phone OTP; see [customer login](backend/01-customer-auth.md). Resellers and staff use multi-factor login. Every reseller query is restricted by `reseller_id` in the backend.

## Data model

```mermaid
erDiagram
    PRODUCT ||--o{ VARIANT : has
    VARIANT ||--o{ LISTING : "sold as"
    VARIANT ||--o{ EXTERNAL_OFFER : "compared with"
    SOURCE ||--o{ EXTERNAL_OFFER : provides
    EXTERNAL_OFFER ||--o{ PRICE_HISTORY : records
    RESELLER ||--o{ LISTING : owns
    RESELLER ||--o{ RESELLER_PLAN : "has over time"
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    LISTING ||--o{ ORDER_ITEM : "sold in"
    ORDER ||--o{ PAYMENT : "paid by"
    ORDER_ITEM ||--o{ AUTHENTICATION : "checked by"
    ORDER_ITEM ||--o{ SHIPMENT : "moves in"
    RESELLER ||--o{ LEDGER_ENTRY : has
```

| Table | Important fields |
|---|---|
| `product` | brand, name, style code, category |
| `variant` | product, colour, size, size system |
| `listing` | variant, seller type (`own` or `reseller`), reseller (empty for own), price, quantity, reserved, status |
| `external_offer` | variant, source, URL, price, in stock, last checked time |
| `order_item` | listing, price and commission terms **copied at purchase**, status |
| `reseller_plan` | commission rate, subscription fee, start and end dates |
| `ledger_entry` | reseller, order item, type, amount; never edited, only corrected by a new entry |

Style code is unique per brand when it exists. Many apparel items may not have one, so it is optional and those products need manual matching.

## Reseller plans

One plan structure covers all three models:

| Model | Commission rate | Subscription fee |
|---|---|---|
| Commission | Set | None |
| Subscription | Zero | Set |
| Both | Set | Set |

Plan changes create a new dated record. Existing orders keep the terms copied at purchase.

## Reseller journey

```mermaid
flowchart LR
    apply[Apply] --> verify[Identity, GST and bank checks]
    verify --> approve[Admin approves and sets plan]
    approve --> list[Create listing]
    list --> review[Listing checks]
    review --> live[Live]
    live --> sold[Sold]
    sold --> hubship[Ship to hub]
    hubship --> authn[Authenticate]
    authn --> payout[Payout becomes eligible]
```

When the payout becomes eligible depends on the return policy, which is open.

## Order item states

An order can contain our item and several reseller items, so **each item has its own state**.

```mermaid
stateDiagram-v2
    [*] --> PendingPayment
    PendingPayment --> Cancelled: expired or failed
    PendingPayment --> Paid: verified webhook
    Paid --> ReadyToShip: own inventory
    Paid --> AwaitingReseller: reseller item
    AwaitingReseller --> AtHub: received
    AwaitingReseller --> Refunded: reseller did not ship
    AtHub --> ReadyToShip: authentic
    AtHub --> Refunded: failed check
    ReadyToShip --> Shipped
    Shipped --> Delivered
    Delivered --> [*]
    Cancelled --> [*]
    Refunded --> [*]
```

Return states will be added when the return policy is decided. Our own inventory should be authenticated when we receive it (**Proposed**).

## Rules that protect money and stock

- **No overselling:** reserve stock in one database transaction with a row lock. Unpaid reservations expire.
- **No double orders:** order creation needs an idempotency key.
- **No fake payments:** verify webhook signatures, amount and currency. Store each event ID once, because gateways can send an event again.
- **Late payment:** if payment arrives after the reservation expired, reserve again if stock exists; otherwise refund.
- **No lost jobs:** save follow-up jobs in an outbox table in the same transaction as the order change. The worker sends them.
- **Reconciliation:** compare our payments and refunds with the gateway every day.

## Main API groups

| Path | Used by |
|---|---|
| `/api/v1/products`, `/search` | Shop, chatbot |
| `/api/v1/products/{id}/prices` | Shop, chatbot |
| `/api/v1/cart`, `/checkout`, `/orders` | Shop |
| `/api/v1/chat` | Shop |
| `/api/v1/reseller/*` | Reseller portal |
| `/api/v1/admin/*` | Admin |
| `/api/v1/webhooks/*` | Payment gateway, courier |

## Security

- Validate all input; rate limit login, search, checkout and chat.
- Card details stay with the payment gateway and never reach our server.
- Encrypt reseller bank and identity data; keep it out of logs.
- Check type and size of uploaded files, and store them off the server.
- Collect only needed personal data, with a deletion process that respects legal record keeping. Confirm obligations under India's data protection law.

## Open decisions

- Payment gateway, cash on delivery, courier.
- Commission rates, subscription fees, payout schedule.
- Return and cancellation policy; who pays when authentication fails.
- Time limit for a reseller to ship to our hub.
- Who authenticates items, and what evidence they record.
- GST, marketplace tax collection and who issues each invoice; confirm with a chartered accountant.
