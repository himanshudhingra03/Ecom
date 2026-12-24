# 04 - AI Chatbot

> Follows the core idea and core rules in [00-overview.md](00-overview.md).

## Purpose

Help customers find products, compare prices and prepare an order in chat. The customer then confirms and pays on the normal checkout page.

## Architecture

```mermaid
flowchart LR
    widget[Chat widget] -->|message| chat[Chat module in FastAPI]
    chat -->|streamed reply| widget
    chat <--> grok[Grok API]
    chat --> tools[Approved tools]
    tools --> services[Backend services]
    services --> db[(PostgreSQL)]
    chat --> redis[(Redis - rate limits)]
    chat --> db
```

Grok never connects to our database. It asks for a tool, the backend validates and runs it, then Grok explains the result. Replies are streamed with Server-Sent Events (**Proposed**).

All Grok calls sit behind one small internal interface, so a model change affects one place.

## Tools

| Tool | What it does | Login needed |
|---|---|---|
| `search_products` | Search by text, brand, size, budget | No |
| `get_product` | Product details and available sizes | No |
| `compare_prices` | Our price, joined resellers and external offers | No |
| `add_to_cart` | Add a buyable listing to this customer's cart | No, uses the current session |
| `get_cart` | Read the current cart | No, uses the current session |
| `get_checkout_link` | Return the checkout page link | Same rule as normal checkout |
| `get_order_status` | Status of the customer's own order | Yes |

There is **no** tool to pay, place an order, change a price, give a discount, refund, or see another customer. The backend takes the user's identity from the session, never from the model.

## Order through chat

```mermaid
sequenceDiagram
    actor C as Customer
    participant B as Chat module
    participant G as Grok
    participant S as Backend services

    C->>B: Find this shoe in UK 9 under 20,000
    B->>G: Message and allowed tools
    G->>B: Call search_products
    B->>S: Validated search
    S-->>B: Live products and prices
    B->>G: Tool result
    G-->>C: Options with product cards
    C->>B: Add the first one
    B->>G: Message
    G->>B: Call add_to_cart
    B->>S: Check stock and add
    S-->>B: Updated cart
    B-->>C: Cart summary and checkout link
    C->>S: Review and pay at checkout
```

## Accuracy rules

- Prices, stock and order status come from a tool call in the current turn, not from model memory.
- **Product cards are drawn from backend data**, not from text written by Grok. A wrong sentence therefore cannot change the displayed or charged price.
- External offers are labelled as comparison only, with their check time.
- If data is missing, the bot says it does not know.
- The bot must not promise authenticity, delivery dates or refunds beyond our published policy.

## Safety and cost

- Treat user messages and product text as untrusted. Scraped text may contain hidden instructions; tool permissions are enforced in code, not only in the prompt.
- Limit messages per session, message length, tool calls per turn and daily spend.
- Do not send addresses, phone numbers or payment data to Grok. Mask personal details that users type where possible.
- Tell customers they are talking to AI.
- Store chats for a limited time, with a deletion option.

## If Grok fails

Use a timeout and one retry. Then show a clear message with normal search. The shop and checkout never depend on the chatbot.

## Quality checks

Keep a fixed set of test conversations and run it before every prompt or model change. It covers correct product and size, exact prices, out-of-stock items, requests for discounts, attempts to read another customer's order, and hidden instructions in product text.

Track tool errors, response time, cost per chat, carts created and orders completed from chat.

## Open decisions

- Grok model; choose it by running the test set and comparing quality, speed and cost.
- Monthly budget and message limits.
- Languages: English only, or also Hindi and Hinglish.
- Handover to a human, and through which channel.
- How long to keep chat history.
