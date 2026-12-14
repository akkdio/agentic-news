---
id: agent-wrong-purchase-liability-intent-ap2-2026-12-05
title: "Who Pays When an AI Agent Gets the Purchase Wrong? — Intent, liability, AP2"
date: 2026-12-01
added_at: 2026-12-05T11:12:00-05:00
source_type: article
surface: offsite_personal_agent
topics:
  - agentic-commerce
  - payments
  - liability
  - intent
  - protocols
  - chargebacks
entities:
  - John Lunn
  - Aarti Bharathan
  - Google
  - AP2
  - OpenAI
  - Visa
  - Mastercard
  - NMI
  - Behind The Checkout
url: https://www.nmi.com/blog/who-pays-when-an-ai-agent-buys-the-wrong-thing/
---

# Who pays when an AI agent gets the purchase wrong?

LinkedIn discussion + article framing (John Lunn / NMI; conversation with Aarti Bharathan, Google AP2 architect, on Behind The Checkout).

## Core thesis

AI agents can purchase on behalf of consumers. When they get it wrong, **who is responsible?** Payments needs an answer as agentic commerce develops. **Merchants should not automatically carry consequences of decisions made by systems they don’t control.** Proving **consumer intent** matters; the industry must rethink accountability.

## Dispute gap (from article / related analysis)

Typical agent-wrong-purchase scenarios: wrong item, wrong size, wrong merchant — cardholder disputes.

Chargeback defense today rests on **human-action** artifacts (IP, device, session, ToS, delivery). In an agent tx those artifacts may still exist and **still not answer** the claim:

- The agent clicked / accepted terms  
- The cardholder authorized the *agent*  
- The cardholder did **not** authorize *this* purchase  

Representment was built for authorization-of-payment; the fight is over authorization-of-the-specific-buy.

**Liability today defaults to the merchant** (MoR). OpenAI-style guidance: merchant selling goods and taking payment is MoR; platform/PSP not MoR for that sale; merchant handles refunds/chargebacks.

No jurisdiction has clear autonomous-agent purchase liability rules. Visa/Mastercard lack a published dispute framework / reason code separating **agent error** from cardholder fraud. Until then, loss lands on merchants.

## AP2 angle

Google **Agent Payments Protocol (AP2)** (Aarti Bharathan among architects): signed **Checkout Mandate** + **Payment Mandate** (and receipts) as non-repudiable evidence of what consumer/agent/merchant agreed. Useful for dispute **evidence**.

AP2 FAQ/spec posture: primary objective is supporting evidence so **networks can establish** accountability later — **does not itself allocate who pays** for a bad agent purchase. Dispute procedure / liability assignment largely **out of scope**. Evidence first; adjudication rules later.

## Podcast color (Lunn × Bharathan)

Example: mandate too loose → agent substitutes (e.g. sheep’s milk vs cow’s milk) → chargeback hits merchant. Unfair on merchants; agent cos / consumers / merchants all blameable; nobody else has put hand up to take the risk. Human-in-the-loop, UX confirmation on substitutions, merchant cues for what agents may buy — mitigations, not a full liability rewrite. Expect chargeback thresholds stressed.

## LinkedIn comment signals (discussion)

- **Card rules / 3DS:** Liability shifts only among scheme members. Agent providers are not issuers; **no reason code routes dispute to the agent** that misread instruction. Until agents take liability by **contract** with networks/merchants, loss stays merchant or issuer regardless of mandate language. *(Dmitry Sergeev)*  
- **Paper trail:** Disputes are about who can show a clean record; agent say-so won’t cut it. Open: is a **signed AP2 record** enough, or will issuers treat as ordinary CNP? *(Sean McAuliffe)*  
- **Budget vs item:** Cardholder may approve a budget but not the exact SKU — need record of what was agreed and when; who holds it — merchant or agent provider? *(Uygar Turantekin)*  
- Chargebacks assume a **human pressed the button**. *(Heitor Göde)*  
- Auth flags only know cardholder-initiated vs merchant-initiated — **no agent-initiated category yet**. *(Anastasiia Brener)*  
- Insurance as peace-of-mind layer (e.g. RMI Agentic). *(Mitesh Tank)*  
- Expectation: AI companies won’t take responsibility. *(Steve Klebe)*  
- Unclear liability = new friction that can cancel UX gains. *(Talha Husnain)*  
- Proof of intent is key. *(Tal Mor)*

## Tracker read

- **Type B Layer 2** problem: not only “can the agent pay,” but **who eats wrong-buy / wrong-intent** losses.  
- Ties to S2S control-plane thesis: identity, mandates, and audit trails belong in the **agent meeting pipe**, not only UI form-fill.  
- Complements corpus: Amex **ACE** / Agent Purchase Protection as rare published authorized-but-wrong framing; ChatGPT Wallet approve-each-buy as interim human gate; McKinsey agency/accountability themes.  
- AP2 / ACP / Wallet prove **consent artifacts** ≠ **liability assignment**.
