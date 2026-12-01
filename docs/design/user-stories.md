# User Stories & Acceptance Criteria

## Context

Our Shopify storefront helps shoppers find PC parts that fit their needs, budget, and existing hardware. These stories cover getting a gaming build recommendation, checking an upgrade, comparing products, understanding recommendations and trends, and adding a recommended item to the cart.

## Content

### 1. Get a gaming PC build within my budget

**Story:** As a first-time PC builder, I want a build recommendation based on my budget and the games I play so that I can enjoy those games at the highest practical settings without overspending.

1. **Given** I've entered my budget and the games I want to play, **when** I ask the AI assistant for a build, **then** it recommends compatible parts whose combined price does not exceed my budget.
2. **Given** I've received a build recommendation, **when** I review the recommended parts, **then** the assistant explains how each part supports my gaming needs.

### 2. Check whether an upgrade fits my current PC

**Story:** As a PC owner planning an upgrade, I want to enter my current PC specs so that I can tell which new parts will work with my setup.

1. **Given** I've entered the specs needed to check a part, **when** I check that part, **then** the system tells me whether it's compatible with my current setup.
2. **Given** a part is incompatible with my setup, **when** I view the result, **then** the system identifies the specific conflict and explains why the part won't work.

### 3. Compare similar products in plain language

**Story:** As a PC parts shopper, I want to compare similar products in plain language so that I can choose the one that best fits my needs and budget.

1. **Given** I've selected two similar products, **when** I compare them, **then** the system explains the key differences and what they mean in everyday use.
2. **Given** the products have different prices, **when** I view the comparison, **then** the system shows the price difference and explains what I'd gain by paying more or give up by paying less.

### 4. Understand why a product is recommended or trending

**Story:** As a first-time PC parts shopper, I want to know why a product is recommended or trending so that I can decide whether it's right for me.

1. **Given** several similar products are available and I've shared my needs, **when** the AI assistant recommends one, **then** it explains how that product fits my needs and why it chose it over a similar option.
2. **Given** a product is labeled as trending, **when** I view its details, **then** the system explains why it's trending and makes clear that popularity is not a personalized recommendation.

### 5. Add a recommended product to my cart

**Story:** As a PC parts shopper, I want to add a recommended product to my cart directly from the chat so that I don't have to search for it again.

1. **Given** the AI assistant has recommended a specific product, **when** I confirm that I want it added to my cart, **then** the assistant adds the exact product without requiring me to leave the chat.
2. **Given** I confirmed the product should be added, **when** the cart update succeeds, **then** the assistant displays a confirmation that names the product.

## Decisions

**MVP:** Stories 2, 3, 4 (criterion 1), and 5 within one PC part category. A shopper can share their needs and setup, check compatibility, compare options, get an explained recommendation, and add it to the cart.

**Longer-term:** Full build recommendations (story 1), trending labels (story 4, criterion 2), saved setup profiles, and support for more part categories.

## Next Steps

- Pick the part category for the MVP.
- Create sample product and compatibility data for that category.
- Turn the MVP stories into issues on our GitHub Project board.
- Design the chat, comparison, and compatibility screens in Figma.
