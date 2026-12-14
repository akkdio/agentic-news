---
id: rain-agent-vaults-scoped-cards-2026-12-09
title: "Rain Agent Vaults: embedded agent wallets, scoped cards, Agent Control Layer"
date: 2026-12-09
added_at: 2026-12-09T13:40:00-05:00
source_type: url_paste
surface: offsite_personal_agent
topics:
  - agentic-commerce
  - payments
  - card-issuing
  - stablecoins
  - controls
entities:
  - Rain
  - Dipocket
  - Visa
  - Mastercard
  - Cross River Bank
  - Agentic Payments Alliance
url: null
---

# Rain Agent Vaults

Product page (marketing). Rain also announced it acquired **Dipocket** to expand payment infrastructure into Europe.

## What it is

An **agent vault** is a balance that lives **inside the agent platform’s own app**. People, businesses, or other agents fund it. The agent receives, spends, and sends money from it. Every flow runs through the **Agent Control Layer**, which applies the rules set by the vault owner.

Example from the page: “Order 20 bags of flour from the mill” → $640, inside the weekly supplier limit → paid with no human approval needed.

## Money flows

| Direction | Rails |
| --- | --- |
| **In** | Bank transfer (instant rails where available), card top-up, stablecoins from any wallet; multi-currency (USD, MXN, EUR…) |
| **Spend** | **Scoped cards** usable at ~175M merchant locations |
| **Send** | Bank payouts in local currency in 80+ countries; stablecoins to another agent’s vault or any wallet |

## Agent Control Layer (scoped cards)

Each scoped card is issued from the vault with rules set at issuance (by the platform or the end user). **Rain enforces the rules at authorization.**

- **How much:** per purchase, per card, per day/week/month
- **Where:** one merchant, a category (travel, software…), or anywhere
- **Until when:** an hour, a trip, a month, a single purchase
- **Who signs off:** which purchases wait for a human and which don’t
- **Platform-wide:** caps on active cards and total spend across vaults

Example rule: “Suppliers and delivery only, up to $1,500 a week.”

## Positioning vs third-party agent wallets

| | Vault inside your app (Rain) | Third-party wallet |
| --- | --- | --- |
| User signs up with | The agent platform | The wallet provider |
| Approval screen | Platform’s rules | Wallet’s |
| Statement name | Platform’s name | Wallet’s |
| Economics | Platform earns **interchange** on spend + fees it sets on payouts and incoming payments | Wallet captures them |

Pitch: third-party wallets serve many platforms, pull users out of the app to pay, and processor wallets cover only a few countries. Rain = white-label, global (Visa/Mastercard **Principal Member**, 80+ markets; programs live in US, Europe/UK, LatAm, Asia).

## Target customers

1. Agentic apps that want to embed payments under their own brand
2. Agentic apps switching off a third-party wallet
3. Payment platforms (card/wallet/account issuers) adding agentic payments

## Developer surface

Cards issued by API with limits in the same call; cards funded from the balance; real-time balance/auth/decline notifications; dashboard + sandbox; per-user and per-card history.

## Regulatory notes (from footer)

Rain is not a bank. Visa debit cards issued by **Cross River Bank**; banking via **SSB** (FDIC). Member of the **Agentic Payments Alliance**.

## Tracker read

- **Surface:** Type B pay layer (Layer 2) — the agent platform’s own wallet, not merchant checkout.
- **Credential model:** scoped **virtual cards** with issuer-side controls at authorization — the VCN/“bridge” camp, versus network tokens (ChatGPT Wallet) or Klarna OPH. Merchant sees a normal card payment.
- **Direct competitor framing to ChatGPT Wallet-style third-party wallets:** platform keeps brand, approval UX, and interchange.
- **Controls = policy at the issuer**, a different spot from the merchant/PSP S2S meeting point in the Paxon pitch. The two complement each other: issuer limits on what the agent may spend, merchant-side layers for cart/OMS/identity.
- Also covers B2B / agent-to-agent money (supplier orders, stablecoin payouts), beyond consumer retail.
