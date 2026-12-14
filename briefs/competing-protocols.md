# Competing Protocols in Agentic Commerce

**Brief updated:** 2026-12-01  
**Based on corpus through:** 2026-12-01  
**Sources:** prior protocol brief sources + Klarna notes + DC360 + AWS AgentCore checkout note

The “protocol wars” aren’t one race — they’re overlapping stacks competing for different jobs.

**First filter every product by surface** ([`agent-surface-taxonomy.md`](agent-surface-taxonomy.md)): **Type A** merchant on-site assistant (e.g. AgentCore in site chat) vs **Type B** off-site personal/platform agent (ChatGPT Wallet, Muse, UCP inbound) vs **Type C** enterprise ops. Protocols below are mostly Type B / rails; AgentCore is Type A.

## 1. Commerce / agent interaction layer

| Protocol | Backers (in corpus) | Job |
| --- | --- | --- |
| **ACP (Agentic Commerce Protocol)** | Stripe + OpenAI | Product data, cart, programmatic purchase (incl. Instant Checkout); SPTs for scoped pay credentials |
| **UCP (Universal Commerce Protocol)** | Google + Walmart/Wayfair/Etsy/Shopify/Target (+ Newegg, Gap, Macy’s…) | Common commerce language into Google AI shopping; merchant-of-record preserved; catalog + checkout path |
| **PAP (Personal Agent Protocol)** | Meta, Shopify, Stripe, Walmart, Synchrony | Secure agent-to-agent, permissions, trust framework |
| **Shopify Agentic Storefronts** | Shopify (platform, not open protocol) | Catalog syndication to ChatGPT/Perplexity + merchant checkout control |
| **Klarna Agentic Product Protocol (APP)** | Klarna | Hosted catalog API for AI agents; ingest Google/Shopify/Amazon/Facebook/CSV/JSON feeds; connect-once multi-agent discovery |
| **Amazon Bedrock AgentCore checkout** | AWS + Stripe / PayPal / Amazon Pay | **Type A** cloud agent runtime; in-conversation checkout; MoR unchanged |
| **Adyen Agentic** | Adyen | **Type B** merchant suite: **Feed** (L1) + **Cart** (backend bridge) + **Payments** (L2, incl. Klarna OPH); one integration across AI platforms; protocol-agnostic posture (ACP/UCP/AP2/Visa/MC — maturity varies) |

**Read:** ACP is the clearest *named* open checkout protocol. UCP/PAP compete/overlap on commerce language. **Klarna APP** = BNPL catalog syndication. **Adyen Agentic** = PSP trying to own Feed+Cart+Pay behind many agents (not build the agent). **AgentCore** = Type A only. **OPH** ⊂ Agentic Payments, not = Adyen Agentic.

## 2. Network trust / payment-authorization layer

| Protocol / platform | Who | Job |
| --- | --- | --- |
| **Visa Intelligent Commerce (VIC)** + **Trusted Agent Protocol** | Visa | Agent identity, directory, agent tokens, intent |
| **Mastercard Agent Pay / Agent Connect** | Mastercard | Tokenized agent pay, verifiable intent, trust intelligence |
| **Amex ACE** | Amex | Registered agents + Agent Purchase Protection / intent |

**Read:** Visa vs Mastercard (and Amex’s closed ACE path) compete to be the **trust rail** — who verifies the agent and attaches intent to the payment. Chase resisting VIC while doing a ChatGPT bilateral is that fight in practice.

## 3. Credential / payment-method model

- **Stripe-style one-time virtual cards (VCNs)** — bootstrap: works on today’s merchants
- **Network tokens** (Agent Pay / ChatGPT Wallet / VIC-style) — networks’ preferred long-term model with agent/intent metadata
- **Klarna Open Payment Handler (OPH)** — **spec** any PSP can implement to expose Klarna to AI agent checkout; **Adyen first in production** (Nov 20 2026); existing Klarna-via-Adyen merchants enable with no new build
- **Adyen Agentic** — Adyen’s **broader suite** (agent discovery + checkout orchestration + payments); OPH is one capability inside it, not a synonym
- **AgentCore + Stripe/PayPal/Amazon Pay** — Type A in-conversation checkout; buyer approves each charge in provider form
- Split from **Klarna APP** (discovery): pay handler ≠ catalog

**Orchestration note (Gr4vy-class):** Type B Klarna agent pay needs **OPH** (or a PSP that has it) on the pay path — not necessarily a full clone of Adyen Agentic. Merchants already on Adyen+Klarna are closest; pure orchestration merchants depend on the orchestrator/PSP roadmap.

Mastercard frames VCNs as a temporary bridge. Parallel fights: catalog syndication (APP / Shopify / ChatGPT feeds / UCP), card credential form (VCN vs network tokens / Wallet), APM-via-OPH, and **where agent checkout lives** (Wallet vs PSP Agentic vs cloud AgentCore).

## 4. Order / fulfillment ops layer (post-checkout)

| Protocol / platform | Who | Job |
| --- | --- | --- |
| **onX (Order Network eXchange)** | Commerce Operations Foundation (Pipe17 co-founder) | Vendor-neutral commerce/order data exchange for ops |
| **Pipe17 Order Operations + MCP** | Pipe17 | Agents query inventory, modify orders, manage returns; route AI-channel orders to WMS/ERP; MACH Agent Ready 2026 |

Dual role: **(1) inventory truth upstream** so Layer-1 discovery/agents don’t sell unfulfillable stock; **(2) post-pay ops** — route, WMS/ERP sync, agent returns/modifies. Complements Shopify Agentic Storefronts / Stripe Agentic Commerce Suite; does not replace Wallet/UCP syndication, but those feeds are weak without ops-grade availability.

## 5. Soft-benefit / brand knowledge layer

- **Shopify Knowledge Base** — merchants control what agents say about their brand (early soft-benefit legibility)
- Thesis: without machine-readable soft benefits, agents optimize price/availability/speed → Amazon/Walmart (and Chase-scale FS) win by default
- Financial services still lacks a clear soft-benefit equivalent in-corpus

## 6. Enterprise inter-agent / security protocols (adjacent)

McKinsey lists these as **under development / not fully mature** for securing agent-to-agent collaboration:

| Protocol | Who |
| --- | --- |
| **Model Context Protocol (MCP)** | Anthropic |
| **Agent Connect Protocol** | Cisco (not Mastercard Agent Connect) |
| **Agent2Agent (A2A)** | Google |
| **Agent Communication Protocol** | IBM |

Enterprise controls that pair with them: IAM for agents as principals, authenticated/logged inter-agent comms, I/O guardrails, full behavioral traceability, sandboxes/kill switches.

## 7. Adjacent, not the same fight

- **MCP / WebMCP (Imprint, Square, OpenAI playbook)** — also used as merchant/agent tooling for rewards/ops/cart actions
- **Plaid Agent Detection / permissioned write** — bank-data gatekeeping for agentic finance

## Synthesis

The sharpest **commerce** competitions are **ACP (+ SPTs/VCNs) vs network token suites (VIC / Agent Pay / ACE)** on payments/trust, and **PAP / UCP / ACP / Shopify channels** on discovery/checkout. Separately, enterprise **A2A security protocols** (MCP / Cisco ACP / Google A2A / IBM ACP) are immature but name the same underlying problem: authenticated, auditable agent identity and action — which is why synthetic-agent-identity risk in McKinsey maps to Trusted Agent / directory debates in payments.
