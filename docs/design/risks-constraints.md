
# Risks & Constraints

## Context

Throughout our previous labs and research, we have identified a few risks and challenges with our project. PC parts are complicated, with many different models, generations and compatibility requirements. Building an AI assistant that understands all of these and gives accurate recommendations can be challenging. We also have limited time to work on our project, which is why we decided to start small with our MVP and gradually work on other features.

## Content

### Technical Risks

| Risk | Potential Impact | How We Can Address It |
|---|---|---|
| AI giving incorrect recommendations | Users might end up buying parts that do not suit their needs, budget or current setup. | Test the AI with different budgets, use cases and PC configurations. Make sure its responses are based on actual product information. |
| Hardware compatibility | There are many different hardware models, generations and specifications. It can be difficult to account for all possible combinations. | Use traditional compatibility checking logic alongside AI. Start with one product category before expanding to others. |
| Incorrect or outdated product information | Product prices, availability and specifications may change or be incorrect. This can affect the recommendations we provide. | Verify specifications using manufacturer information and use Shopify for product prices and stock availability. |
| Incomplete information from users | Some users may not know what parts they currently have in their PC. | Ask follow-up questions where needed. Avoid telling users that a part is compatible if we do not have enough information. |
| AI response time | If the AI takes too long to respond, it might make the shopping experience more frustrating rather than easier. | Keep the initial features simple and test how quickly the AI responds to different questions. |
| Reliance on Shopify | Our store and several of its features depend on Shopify. Any limitations or outages may affect our project. | Explore Shopify's capabilities early and make sure our intended features can work with the platform. |
| Reliance on suppliers | Changes in product availability or issues with suppliers may affect purchases and recommendations. | Check product availability and suggest alternatives where possible. |

### User Experience Risks

| Risk | Potential Impact | How We Can Address It |
|---|---|---|
| Technical jargon | Our target users may still struggle to understand the differences between PC parts. | Explain technical terms, product differences and specifications in simple everyday language. |
| Going over budget | Users may spend too much on one component without understanding how it affects the rest of their build. | Keep track of the user's budget and explain what they gain or lose by spending more or less on a part. |
| Unclear compatibility warnings | Users may not understand why a part is incompatible or whether a warning is something they can ignore. | Clearly explain what the issue is, why it matters and what alternatives the user has. |
| Lack of trust in AI | Users may not feel confident buying a product just because an AI recommends it. | Explain why each product was recommended and how it aligns with the user's needs. Be clear when the AI is unsure about something. |
| Privacy and security | Users may accidentally share personal or sensitive information while interacting with the AI. | Only collect information needed for our features and rely on Shopify to handle personal and payment information. |

### Team & Development Risks

| Risk | Potential Impact | How We Can Address It |
|---|---|---|
| Limited time | All four of us have work and other academic commitments, which makes it difficult to work on all our initial ideas. | Focus on completing the MVP first and set realistic deadlines for our tasks. |
| Growing project scope | We are still coming up with new ideas, and trying to work on all of them at once may slow down our progress. | Add new ideas to our backlog and prioritize them together during check-ins. |
| Taking on too many tasks | Team members may struggle to finish their tasks on time. | As decided in Lab 4, each member can have a maximum of two tasks in progress at a time. |
| Communication delays | Since we have different schedules, waiting for responses or decisions may delay other tasks. | Share updates and blockers on Discord and respond to team messages within a day. |
| Tasks getting stuck | Since Kanban does not have fixed sprints, some tasks may remain unfinished for too long. | Review tasks that have been stuck for more than three days during our team check-ins. |
| Code and integration issues | Features developed separately may not work properly together. | Work on separate branches and have at least one other team member review each task before it is considered completed. |

### Constraints

- **Time and resources:** We have four team members with limited time alongside our work and other courses.
- **MVP scope:** Our initial MVP will focus on one product category. We want to make sure our core features work properly before expanding to full PC builds.
- **Platform:** We are building our store on Shopify and need to work within its capabilities and limitations.
- **Data:** Our recommendations and compatibility checks will depend on how much accurate information we have about each PC component.
- **Privacy:** We will use synthetic customer and product data during development. No personal customer data will be stored outside Shopify.
- **Performance:** The AI assistant should respond quickly enough to make the shopping experience smooth.
- **Accessibility:** We want to support voice-assisted navigation, as mentioned in our project proposal.
- **Reliability:** Our project proposal sets a target of 99.9% uptime, which will also depend on the services we rely on.
- **Usability:** Our store should be easy to use on both mobile and desktop, especially for people who have little knowledge of PC hardware.

## Decisions

- Use traditional compatibility checking logic alongside AI recommendations. (Team, Oct 26, 2026)
- Focus on one product category for our initial MVP. (Team, Oct 29, 2026)
- Use Kanban and GitHub Projects to organize and track our tasks. (Team, Oct 29, 2026)
- Limit each member to two tasks in progress and have another team member review each completed task. (Team, Oct 29, 2026)
- Use Shopify for our storefront, cart and checkout.
- Use synthetic data during development.

## Next Steps

- [ ] Decide which product category we want to start with for our MVP.
- [ ] Figure out what product information and compatibility rules we need for that category.
- [ ] Prepare different PC configurations to test our compatibility checker.
- [ ] Test whether the AI gives accurate and relevant recommendations within the user's budget.
- [ ] Explore any Shopify limitations that might affect our intended features.
- [ ] Test the complete flow from asking the AI for a recommendation to adding a product to the cart.
- [ ] Assign owners and deadlines to our tasks on GitHub Projects.
- [ ] Revisit our risks and constraints as we make more progress.

## References

- Lab 3 - Team Requirements Packet
- Lab 4 - Development Method, Updated Team Contract and Status Check-in
- Team G7 - Project Proposal