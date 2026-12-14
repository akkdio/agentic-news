---
id: adyen-agentic-feed-cart-payments-2026-12-01
title: "Adyen Agentic: Feed, Cart, Payments — protocol-agnostic merchant infrastructure"
date: 2026-06-16
added_at: 2026-12-01T13:59:00-05:00
source_type: note
surface: offsite_personal_agent
topics:
  - agentic-commerce
  - payments
  - discovery
  - protocols
  - merchants
  - orchestration
entities:
  - Adyen
  - Klarna
  - OpenAI
  - Google
  - Visa
  - Mastercard
  - Meta
  - Gr4vy
---

# Adyen Agentic — merchant infrastructure for AI shopping agents

Adyen Agentic is Adyen's infrastructure for enabling merchants to sell products and accept payments through AI shopping agents.

The key idea: merchants integrate with Adyen **once**, rather than building separate integrations for ChatGPT, Google Gemini, and every other AI shopping platform.

**Announced:** June 16, 2026.

## 1. Three components

### Agentic Feed
Makes merchant product catalogs available to AI agents:

- Product descriptions
- Real-time pricing
- Inventory and availability

### Agentic Cart
Connects AI agents to existing merchant commerce infrastructure:

- Cart creation
- Tax calculation
- Fulfillment
- Order management
- Existing checkout systems

### Agentic Payments
Handles the payment and security layer:

- Payment token portability
- Authentication
- Fraud and risk management
- Merchant-of-record preservation
- Agent-initiated transactions

Klarna **OPH** (live Nov 20, 2026) sits under Agentic Payments as one payment-method capability — not the whole suite.

## 2. Protocol / ecosystem involvement

Adyen positions as **protocol-agnostic**, rather than tied to one AI ecosystem.

| Protocol / ecosystem | Adyen's involvement |
| --- | --- |
| OpenAI ACP | Foundational support and ecosystem integration |
| Google UCP | Early endorsement and ecosystem participation |
| Google AP2 | Collaboration on agent payment standards |
| Klarna OPH | Live integration for Klarna payments |
| Visa Agentic Ready | Collaboration on agent recognition, tokens and risk |
| Mastercard | Strategic ecosystem partnership |

**Caveat:** participation, endorsement, and actual production integration are different levels of support — do not treat all rows as fully operational protocol implementations. Klarna OPH is a concrete production example.

## 3. Practical flow (illustrative)

1. **Product discovery** — Customer asks an AI agent; agent uses merchant info via **Agentic Feed**.
2. **Cart creation** — **Agentic Cart** connects to merchant backend: cart, tax, shipping, order systems.
3. **Payment selection** — Customer picks card, Klarna, etc.
4. **Payment authorization** — **Agentic Payments**: tokenization, auth, risk.
5. **Order completion** — Merchant processes via existing systems; keeps customer relationship.

## 4. Merchant benefits (claimed)

- One integration across multiple AI commerce platforms
- Payment choice beyond cards
- Extend existing fraud/auth to agent-initiated txs
- MoR / customer ownership retained
- Adapt as new agentic protocols emerge

## 5. Maturity

- June 2026 announcement: **limited availability for US enterprise merchants**, global expansion planned
- Compatibility with **Meta’s AI checkout** announced
- Nov 20, 2026: Klarna OPH integration is a concrete live payment-method example

## Assessment

Adyen aims to be the **payments and commerce infrastructure layer behind agentic commerce** — not the shopping agent itself.

Strategic split:

- OpenAI / Google — AI commerce experiences and protocols
- Visa / Mastercard — network capabilities for agentic txs
- Adyen — connect merchants, commerce infra, payment methods, and AI platforms

Longer-term question: does Adyen Agentic become a **universal orchestration layer across ACP, UCP, AP2, etc.**, beyond supporting Klarna OPH?
