# Competitor / Market Analysis

Before proposing a solution, the market for AI-assisted support tooling was reviewed to avoid recommending something naive or already commoditized.

## Zendesk (Intelligent Triage / Copilot)
Reads the first message of an incoming ticket to identify customer intent, then routes tickets to the right team, prioritizes urgent requests, and surfaces context to the agent before the ticket is even opened. A management-level dashboard provides trend analysis and can flag repetitive manual tasks worth automating. Sold as an add-on layered onto Zendesk's existing helpdesk suite, meaning adoption typically requires the full platform, not just the AI layer.

## Intercom Fin
An autonomous agent that attempts to fully resolve customer questions itself — across chat, email, WhatsApp, and other channels — rather than only suggesting a reply to a human agent. It hands off to a person only when it cannot confidently resolve the issue. Reported resolution rates across companies using it range from roughly 50-70% of conversations handled without human involvement. Pricing is usage-based, charged per resolution, in addition to separate per-seat costs.

## Freshdesk (Freddy AI)
Classifies incoming tickets by topic, urgency, and sentiment, then routes them automatically based on configurable rules. The product is split into three components: a customer-facing bot that resolves simple queries independently, a Copilot that assists human agents while they respond, and an Insights layer for analytics. Bundled into Freshdesk's Pro/Enterprise plans, with a limited number of free automated sessions before per-session billing applies.

## Pattern Across All Three
Each competitor separates two distinct capabilities:
1. **Triage/routing** — classify the ticket and send it to the right place
2. **Resolution** — actually answer the customer, with or without a human involved

## Implication for This Client
Given the client has no existing helpdesk tool, wants both automation *and* visibility, and explicitly wants humans handling complex/sensitive cases, the proposed solution borrows the routing/categorization pattern common to all three, layers in a priority queue (a specific pain point this client has that isn't the headline feature of any competitor), and deliberately limits bot-driven resolution to low-complexity categories only — rather than adopting any single vendor's full approach wholesale.
