# Architecture & Components

## Context

This section explains how our AI PC shopping website will be built. The store itself runs on Shopify which will handle hosting, our cart and checkout. We will integrate features that are included with Shopify’s premium accounts. On top of Shopify’s pre-existing features, we will add: AI shopping assistant, a compatibility checker, a comparison tool and preset builds. All of these features will be built around one source of truth of a database of components and their specifications. Our compatibility checker uses AI to do the preliminary research, then constructs fixed rules. It will also have an update cron job to scan for new parts. Users will also be able to request research on parts. The AI assistant explains results in plain language. For the MVP we start with one simple air cooling build and expand from there.

## Content

### System overview

```mermaid
flowchart LR
    U["Shopper (browser)"] --> SF["Shopify storefront<br/>theme, product pages, cart, checkout"]
    SF --> CW["AI chat widget"]
    SF --> TOOLS["Comparison tool &<br/>preset builds pages"]
    CW --> BE["Our backend<br/>(Shopify app)"]
    TOOLS --> BE
    BE --> CC["Compatibility checker<br/>(rule-based)"]
    BE --> AI["AI model API (LLM)"]
    BE --> DB[("Spec database<br/>specs, rules, presets")]
    CC --> DB
    BE --> SAPI["Shopify API<br/>products, prices, stock"]
    RJ["Parts research job<br/>(scheduled cron + user requests)"] --> AI
    RJ --> DB
    SF --> CO["Shopify checkout<br/>payments, shipping"]
```

### Components

| Component | What it does | Proposed technology |
|---|---|---|
| **Shopify storefront** | Product catalogue, search, cart, checkout, user profiles | Shopify theme (Liquid, HTML/CSS/JS) |
| **AI chat widget** | AI chat system where customers use natural language to build a compatible PC | Shopify theme app extension (JavaScript) |
| **Backend** | Receives requests from the widget and tool pages, updates database if needed, calls the compatibility conditions, and returns the answer in natural language| Node.js Shopify app, connected through a Shopify App Proxy |
| **Compatibility checker** | Checks parts against each other using fixed rules (CPU ↔ motherboard socket, RAM ↔ motherboard type, GPU length ↔ case, total wattage ↔ PSU) | Rule functions in the backend |
| **Parts research job** | Uses AI to do the preliminary research and data scraping parts specs, then updates the items in the spec database. Runs a cron job every week to update for new releases | Scheduled cron job + LLM API |
| **AI assistant logic** | Takes inputs from user: budget, use case and compatibility list, into plain-language recommendations and "why this part?" notes | LLM API, with prompts that only use our product and spec data |
| **Spec database** | Stores component specs, compatibility rules and preset builds (see [Data & Content](data-content.md)) | Hosted database (e.g. PostgreSQL) |
| **Comparison tool & preset builds** | In chat comparisons in plain language, and preset builds by budget | Theme pages that call the backend |
| **Testing & QA** | Several compatibility tests, logic tests and security | Test cases tracked on GitHub Projects |

### Example flow: "Build me a gaming PC for $1,000"

1. Shopper inputs their budget and use cases into  **AI chat widget**.
2. Chat sends request **backend** through the Shopify App Proxy.
3. Backend gets the products in stock and their prices from the **Shopify API**, and their specs from the **spec database**.
4. AI picks candidate parts that fit the budget and runs them through the **compatibility checker**.
5. The widget shows the build with a compatibility status, a total cost, and an **Add all to cart** button.
6. Checkout supported with **Shopify checkout**

### Upgrade check flow

1. Shopper enters (or loads saved build from profile) specs of their current PC and which parts they want to keep the same
2. When they view a part, AI runs the **compatibility checker** against their saved specs to see what is possible
3. The result shows ✅ compatible, ⚠️ warning, or ❌ not compatible with justification. If any information is missing, or if it's better to change more parts, agent can suggest and ask more questions.

### Why it is split this way

- **AI researches, rules decide, AI explains.** AI speeds up the research on new parts, but its findings are saved as fixed data so the information can be consistent, also reduces AI API cost. Compatibility strives for yes/no but also does research on user edge cases and mods on forums that are simple,  and the AI explains the result. This reduces the risk of incorrect recommendations.
- **Shopify handles store logic.** Hosting store, product listing, prices, inventory, shipping, payments and accounts stay. 
- **One data source.** The checker, the comparison tool and the AI all read the same specs, they should never disagree with each other.

## Decisions

- Build the store on Shopify and use Shopify checkout for all payments
- Compatibility checks use fixed rules built from AI-assisted research, kept up to date by a cron job and user requests 
- MVP starts with one simple air cooling build before expanding 
- Exact technologies (backend hosting, database, AI model) are proposed and will be confirmed at the next sync meeting 

## Next Steps

- [ ] Set up the Shopify development store and theme repo
- [ ] Prototype the chat widget on the storefront, ERDs
- [ ] Build the first backend endpoint that runs the compatibility checker 
- [ ] Update this diagram as components or decisions change 
