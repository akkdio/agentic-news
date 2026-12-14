# Ecosystem pitch: Adyen front door · Gr4vy merchant layer · OMS truth

**Audience versions + S2S vs UI**  
**Date:** 2026-12-01  
**Owners:** Paxon Commerce (narrative)  
**Status:** Partner discussion draft — depends on Adyen allowing Gr4vy as Agentic cart `baseUrl`

---

## S2S strategy (shared)

**North star:** Agent traffic consolidates into one **server-to-server pipe** where agents meet the merchant stack:

```text
AI agents → Adyen Agentic (recognition, policy, partner surface)
         → Gr4vy (catalog/cart/tax context, pay, order map, lifecycle, webhooks)
         → OMS / inventory (Pipe17, Manhattan, or native)
         → Adyen payments (auth, capture, refund)
```

Adyen keeps the **agent relationship and acquiring**. Gr4vy absorbs **merchant-side Agentic implementation**. OMS keeps **inventory and fulfillment truth**. Merchants keep **one integration** (Gr4vy).

**Proposition to Adyen:** Allow Gr4vy to act as the merchant’s Agentic Commerce integration layer. Adyen gets accelerated distribution and volume; Gr4vy gets orchestration; merchants get one build.

**Non-negotiable technically:** Gr4vy must implement catalog/cart/order (and inventory/tax) interfaces Adyen calls — not payment-only — or the merchant still owns the burden. This is outside Gr4vy's stated strategic intent to be a payments transaction layer only — but this is one way Gr4vy can move to the center of the agent path: build the needed connectors to OMS and tax vendors.

---

## Why the UI / browser agent path is a short-term GTM bridge

**What it is:** ChatGPT Wallet–class flows where the agent uses a cloud browser and fills the merchant’s existing checkout (network token in the form). No new cart APIs. Fastest path to early agent GMV.

**GTM limits (why it is not the end state):**

| UI / browser checkout | S2S “one pipe” |
| --- | --- |
| Ships without merchant Agentic build | Requires Adyen Agentic + cart layer (Gr4vy) |
| Identity/policy scattered (CDN, fraud, each site) | Identity/policy at the **agent meeting point** (Adyen) |
| Fragile ops (bot blocks, form variance) | Standardized session contract |
| Hard to map agent intent → order → money lifecycle | Gr4vy holds transaction context; OMS + captures/refunds stay coherent |
| Fine for learning and interim volume | Required for scale, audit, bank/network trust |

**Line:** Browser checkout is how you **get in the market**. S2S is where you **put identity, policy, and durable GTM** — one pipe, many agent brands, same merchant stack.

---

## Pitch by audience

### 1. Adyen

**Ask:** Allow Gr4vy (via Paxon merchants) as the registered Agentic cart / order callback layer (`agentic/configuration` `baseUrl`).

**You keep:** Agent partnerships (OpenAI/Meta AI posture), trusted entry, payment processing.

**You gain:**

1. **Adoption** — Gr4vy-integrated merchants turn on Agentic without another heavyweight build.  
2. **Volume** — auth/capture/refund still on Adyen.  
3. **Distribution** — Gr4vy/Paxon as integration partners for Agentic, not competing agent hubs.

**Distinction:** We are not asking you to surrender agentic commerce or payments. We are offering to **take the merchant-side implementation burden** so Agentic scales faster.

**UI vs S2S:** Support Wallet/UI as the bridge; prioritize S2S so identity and policy live where agents already meet you.

---

### 2. Gr4vy

**Ask:** Become the **merchant integration layer for Adyen Agentic** — implement Adyen’s cart/session/order callbacks; keep owning payment lifecycle (capture/refund) for agent orders like every other channel.

**You gain:** Expansion from pay orchestration → **true agentic commerce layer** (cart + order context + OMS/inventory connectors). Stickiness with merchants who refuse a second Agentic build. Strategic seat behind Adyen’s agent front door (priority you are unlikely to win alone with OpenAI/Meta in the near term).

**You build:** Catalog/cart/tax/inventory connectors (Pipe17, Manhattan, native OMS) — not “receive a payment request” only.

**GTM:** Sell “Agentic-ready on Adyen without re-platforming” — UI path keeps working on existing Gr4vy checkout meanwhile.

---

### 3. Paxon Commerce

**Ask (internal GTM):** Package and sell the assembled stack — merchant relationships + Gr4vy + Adyen-via-Gr4vy + Pipe17/Manhattan warehouse/OMS paths.

**You gain:** Differentiated offer: agent S2S + payments/fraud + inventory truth under one commercial motion. Attach Pipe17 (and Manhattan) to payments deals and vice versa. Own the “one integration” story for your merchants.

**Positioning:** Paxon operates the merchant relationship; Adyen is the agent door; Gr4vy is the commerce/pay fabric; Pipe17/Manhattan are inventory/OMS truth.

**Caveat to sell honestly:** Full S2S depends on Adyen allowing Gr4vy as cart URL; until then, harden UI/Wallet acceptance on Gr4vy→Adyen and roadmap the S2S layer.

---

### 4. OMS vendor (e.g. Pipe17)

**Ask:** Be the **inventory and order-ops source of truth** behind Gr4vy’s Agentic cart callbacks and post-auth fulfillment — especially for Paxon/Pipe17 merchants.

**You gain:** End-to-end story — not only post-checkout routing. Agent carts check **sellable** stock before Adyen authorizes; orders land in the same ops network; returns/modifies stay in your lane. Co-sell with Paxon on payments/fraud + ops.

**Exception:** Shopify/Pipe17-shaped merchants. Non-Pipe17 merchants need Gr4vy→native OMS.

**UI vs S2S:** UI can still create messy agent orders; S2S + your inventory API is how agents stop overselling.

---

### 5. Merchant

**Ask:** Stay on (or adopt) Gr4vy; enable Adyen Agentic through that layer when available — don’t build a parallel Agentic stack.

| Today (DIY Adyen Agentic) | Proposed |
| --- | --- |
| Connect catalog, cart APIs, OMS, pay, webhooks, agent↔order mapping | Connect / keep **Gr4vy** |
| New channel = new project | Reuse existing Gr4vy + OMS |
| Own Agentic maintenance | Consume Gr4vy webhooks; OMS as today |

**You keep:** MoR, pricing, fulfillment, customer relationship. Captures/refunds still flow OMS → Gr4vy → Adyen.

**Near term:** Agent UI/Wallet may hit your existing checkout — make sure fraud/bot tools allow legitimate agent pays. **Medium term:** Same Gr4vy integration answers Adyen S2S so identity/policy and inventory truth sit in one controlled pipe.

---

## One-liners (cheat sheet)

| Audience | Line |
| --- | --- |
| **Adyen** | Keep the agent door and the money; let Gr4vy be the merchant Agentic implementation layer. |
| **Gr4vy** | Don’t chase OpenAI alone — sit behind Adyen and become the cart+pay+OMS fabric. |
| **Paxon** | We assemble and sell Adyen + Gr4vy + Pipe17/Manhattan as one merchant offer. |
| **Pipe17** | You are inventory truth in the S2S pipe; we bring payments/fraud and distribution. |
| **Merchant** | One Gr4vy integration; Adyen for agents; OMS unchanged. |
| **S2S vs UI** | UI is the on-ramp; S2S is where identity, policy, and scale live. |
