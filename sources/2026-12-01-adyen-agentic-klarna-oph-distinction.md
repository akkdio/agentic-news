---
id: adyen-agentic-klarna-oph-distinction-2026-12-01
title: "Adyen Agentic vs Klarna Open Payment Handler (OPH) — first production OPH"
date: 2026-11-20
added_at: 2026-12-01T13:58:00-05:00
source_type: note
surface: offsite_personal_agent
topics:
  - agentic-commerce
  - payments
  - bnpl
  - protocols
entities:
  - Adyen
  - Klarna
  - Gr4vy
---

# Adyen supports Klarna Open Payment Handler (as of Nov 20, 2026)

As of **November 20, 2026**, Adyen supports Klarna's **Open Payment Handler (OPH)** through its **Adyen Agentic** product suite.

## What Adyen supports

- **Open Payment Handler:** Adyen has implemented Klarna's published open payment handler specification.
- **Klarna payments:** AI shopping agents can offer Klarna as a payment option during agent-driven checkout.
- **Flexible payments:** Customers can pay in full, use interest-free installments, or access financing.
- **Customer authorization:** Shoppers must review and explicitly confirm purchases before payment.
- **Existing merchants:** Merchants already offering Klarna through Adyen can enable it without additional integration work.

## Is Adyen the first?

**Yes — first implementation.** According to Klarna, Adyen is the first payment provider to bring its Open Payment Handler specification into production.

## Important distinction (two separate concepts)

| Concept | What it is |
| --- | --- |
| **Klarna Open Payment Handler (OPH)** | A **specification** that allows payment providers to expose Klarna as a payment option to AI shopping agents. Any PSP can implement it. |
| **Adyen Agentic** | Adyen's **broader product suite** for agent-driven product discovery, checkout orchestration, and payments — of which Klarna OPH is one capability. |

Implication for orchestration (e.g. Gr4vy): supporting Type B Klarna agent pay may mean implementing **OPH** (or routing to a PSP that has), not necessarily rebuilding all of “Adyen Agentic.” Merchants on Adyen+Klarna already can flip OPH on; merchants on Gr4vy need Gr4vy and/or their connected PSPs to expose OPH-equivalent agent methods.
