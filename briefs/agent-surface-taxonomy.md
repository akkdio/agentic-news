# Agent surface taxonomy (do not conflate)

**Brief updated:** 2026-12-01  
**Purpose:** Keep on-site store chat distinct from off-site personal shopping agents when ingesting or answering.

Vendors often call both “AI shopping agents.” For this tracker they are **different products**.

---

## Type A — Merchant-owned on-site assistant (conversational commerce)

**Shopper is already on the merchant’s website/app** and chats with **the store’s** AI.

| | |
|---|---|
| **Whose agent?** | Merchant’s |
| **Where?** | Embedded chat / widget on merchant property |
| **Job** | Help browse *this* catalog, recommend, check out |
| **Inventory** | Merchant feed/APIs (e.g. Pipe17 → agent tools) |
| **Checkout** | In-chat approve + pay (e.g. AWS Bedrock **AgentCore** + Stripe/PayPal/Amazon Pay) → order to merchant backend |
| **Feel** | “Chat with the store, then buy” |
| **Corpus examples** | AWS AgentCore checkout; Squaremates/Sidekick-like *merchant* AI (seller-side, related but not shopper chat) |

**Not required:** moving customer service to AWS; hosting the whole site on Bedrock. AgentCore is optional runtime for *this* chat agent.

---

## Type B — Off-site personal / platform shopping agent (agentic commerce proper)

**Shopper is in ChatGPT, Muse, Perplexity, Gemini, etc.** Their agent acts across merchants.

| | |
|---|---|
| **Whose agent?** | Platform / user’s personal agent |
| **Where?** | Off merchant site first; may hit site, feeds, or APIs |
| **Job** | Discover, compare, buy across the web on user’s behalf |
| **Inventory** | Feeds / protocols: ChatGPT Commerce Partner feed, **Klarna APP**, **Google UCP**, Shopify Catalog/Agentic Storefronts, browser + Web Bot Auth |
| **Checkout** | ChatGPT Wallet (network tokens), network Agent Pay / VIC, Klarna Open Payment Handler via PSP, merchant checkout handoff |
| **Feel** | “My AI went and bought it” |
| **Corpus examples** | ChatGPT Wallet; Muse; Walmart Agent Profiles/Gateway for *incoming* third-party agents; Amazon.com blocking third-party agents |

**Merchant readiness for Type B** ≠ building Type A. Type B needs discoverability + acceptance (feeds, bot auth, fraud, payment handlers), not a Bedrock chat widget.

### Type B problem set (tracker framing)

For Muse/ChatGPT-class agents, the open issues stay:

1. **Catalog into the agent** — feeds / APP / UCP / Shopify Catalog / crawl  
2. **Pay into merchant systems** — Wallet / Agent Pay / Klarna handler / PSP agentic suites → MoR + order create  
3. **Post-checkout ops** — validate, route, fulfill, sync WMS/ERP, **returns/modifies** when the agent comes back  

**Critical dependency:** Layer **1 needs Layer 3 truth**. Agents that only see a marketing/product feed will recommend and sell wrong availability. Real ATI / location / sellable qty lives in order ops / WMS (e.g. **Pipe17** via MCP/onX). So Pipe17 is not “only post-checkout”:

- **Upstream into Layer 1:** inventory truth the agent (or the feed builder) should query before promising a buy  
- **Downstream as Layer 3:** after pay — route, sync ERP/WMS, agent-driven order modify/returns  

Syndication protocols (UCP/APP/ChatGPT feed) move *catalog shape* into Muse/ChatGPT; ops platforms move *fulfillable truth*. Type B breaks if those stay disconnected.

### Bundled merchant suites vs thin orchestration

**Adyen Agentic** (announced Jun 2026) packages more than pay:

| Component | Type B layer |
| --- | --- |
| **Agentic Feed** | Layer 1 (catalog, price, availability to agents) |
| **Agentic Cart** | Bridge into merchant cart/tax/OMS/checkout |
| **Agentic Payments** | Layer 2 (tokens, auth, fraud, MoR; includes Klarna **OPH**) |

Thesis: one Adyen integration → many AI platforms (ACP/UCP/etc.), with uneven production maturity (OPH live; other protocol rows often endorsement).

**Gr4vy-class orchestrators** (pay-focused) primarily address **Layer 2**. A Gr4vy merchant still needs Layer 1 syndication + truth and Layer 3 ops unless the orchestrator expands or the merchant uses a suite like Adyen Agentic (or Shopify/Stripe agentic stacks) for Feed/Cart.

---

## Type C — Enterprise / back-office agents (adjacent)

Internal agents that approve invoices, underwrite, operate infra, CS ops. Risk/governance heavy (McKinsey). Not shopper checkout unless explicitly tied.

---

## Quick test

Ask: **Is the shopper already on my site talking to my chat — or is an external AI acting for them?**

- On my site + my chat → **Type A**  
- External AI (ChatGPT/Muse/…) → **Type B**  
- Internal employee/ops automation → **Type C**

## Amazon split (same company, different types)

- **AWS AgentCore** → helps merchants build **Type A**  
- **Amazon.com retail blocks** many third-party agents → posture toward **Type B** traffic  

Do not treat “Amazon enables agent checkout” as “Amazon.com welcomes Muse/ChatGPT shopping.”

## Ingest / answer rule

When indexing or synthesizing a source, tag or state the surface:

- `surface: merchant_onsite_assistant` (Type A)  
- `surface: offsite_personal_agent` (Type B)  
- `surface: enterprise_ops` (Type C)  
- or mixed, with both called out  

Never imply AgentCore (or similar) makes a merchant ready for Type B agents by itself.
