# Data & Content

## Context
This section covers the data our PC parts shop stores and uses, and the content users see. That includes product and spec data for the compatibility checker, user profiles and saved builds, data for the AI assistant's recommendations, and the plain-language explanations that came out of peer testing. Products, carts and checkout run on Shopify, so payment and shipping data stay with Shopify, not in our own storage.

## Content

### Data we store and use

| Data | What it holds | Source | Used by |
|---|---|---|---|
| **Product catalog** | Name, brand, category, price, stock, images | Shopify store | Shop pages, AI chat, cart |
| **Component specs** | CPU socket (e.g. AM4/AM5, LGA1700), chipset, RAM type (DDR4/DDR5), form factor, PCIe version, power draw (TDP), PSU wattage, GPU length, case clearance | Manufacturer spec sheets, entered by our team | Compatibility checker, comparisons |
| **Compatibility rules** | Which spec values must match (CPU ↔ motherboard socket, RAM ↔ motherboard type, GPU length ↔ case, total wattage ↔ PSU) | Written by our team | Compatibility checker |
| **Performance data** | Benchmark scores / expected FPS tiers for CPUs and GPUs | Public benchmark sources (cited) | AI recommendations, "what you gain for the extra $" |
| **Preset builds** | Ready-made part lists by budget (e.g. $1000 / $1500 / $2000 CAD) and use case | Built and checked by our team | Preset builds page, one-click add to cart |
| **User profile** | Budget, use case (gaming, school, editing), saved current PC specs | Entered by user | Upgrade checks (persona Sam), recommendations |
| **Cart & wishlist** | Selected parts, saved items, sale/stock alerts | Shopify + user | Checkout, wishlist notifications |
| **Chat history** | User questions and AI answers in a session | AI chat | Keeping context in a conversation |

### Content users will see
- **Plain-language glossary:** short, jargon-free explanations of terms that confused our peer testers, e.g. AM4 vs AM5, DDR4 vs DDR5, PCIe SSD vs SATA SSD, wattage, CPU/GPU naming (Ryzen 5 vs 7, Core i5 vs Core Ultra, RTX vs Radeon).
- **"Why this part?" notes:** each recommendation explains in one or two sentences how it fits the user's budget and use case.
- **Brand version explanations:** why the same GPU costs more from ASUS, MSI or Gigabyte (cooling, size, factory overclock) and whether the difference matters.
- **Compatibility messages:** a clear ✅ compatible / ⚠️ warning / ❌ not compatible status, with the reason in simple words and whether a warning is safe to ignore.
- **Budget display:** a running total next to the user's budget, so they don't go over by accident.

### Privacy and data protection
- Passwords, card details and shipping addresses are handled by Shopify's secure checkout. We never store them in our own data.
- Saved PC specs and chat history are linked to the user's account only, and users can delete them.
- We collect only what a feature needs (budget, use case, current parts).

## Decisions (if any)
- Use Shopify as the source of truth for products, prices, stock and checkout — Zachary Bennett, Nov 30, 2026
- Keep component specs and compatibility rules in our own structured data (not only in product descriptions), so the checker and the AI use the same facts — Zachary Bennett, Nov 30, 2026
- Write all user-facing explanations at a beginner reading level and avoid marketing names unless we explain them — Zachary Bennett, Nov 30, 2026

## Next Steps
- [ ] List the spec fields needed for each part category (CPU, motherboard, RAM, GPU, PSU, case, storage, cooler) (Zachary Bennett, Dec 7, 2026)
- [ ] Write the first compatibility rules: socket, RAM type, PSU wattage, GPU fits case (Zachary Bennett, Dec 14, 2026)
- [ ] Draft 15–20 glossary entries from the peer test confusion points (Zachary Bennett, Dec 14, 2026)
- [ ] Put together one $1500 CAD gaming preset build and check that it is compatible (Zachary Bennett, Dec 14, 2026)