---
id: payman-sardine-agentic-b2b-fraud-case-2026-12-15
title: "Payman agentic B2B fraud case — KYC bypass, open banking, AI voice; turns to Sardine"
date: 2026-12-15
added_at: 2026-12-15T10:50:00-05:00
source_type: article
surface: enterprise_ops
topics:
  - agentic-commerce
  - fraud
  - payments
  - b2b
  - open-banking
entities:
  - Payman
  - Sardine
  - Akash Desai
  - Novo
  - Tyllen Bicakcic
url: null
---

# Agentic Commerce already has fraudsters (Payman × Sardine)

LinkedIn-style case write-up (Sardine / ecosystem voice). Payman = B2B payment automation (payment ops) with AI; core pattern includes **pre-approved payees** for AI agents.

## Attack path (as told)

1. Fraudster got through **KYC** using **compromised credentials**.
2. Used **open banking** to link a **different bank account**.
3. Loaded **$500**, then tried two test txs (**$100**, **$200**) **immediately** after funding — PSP did **not** flag the load→spend anomaly.
4. Loaded **$100k** (upper limit) and tried to **spend immediately** — another obvious anomaly.
5. Recipient bank in **Pristina (Kosovo)** — noted as coincidentally where a Payman founder is from; account/recipient looked odd relative to pre-approved-payee norms.

## Human verification (pre-automation)

Payman was early and lacked an automated fraud stack. They **called** the “customer.” Fraudster used an **AI voice modifier** to mask an Eastern European–sounding accent. Payman **refused** the transaction (fraudster protested), then sought help.

## Outcome / product

Akash Desai (ex Novo orbit; newly at Payman) pointed them to **Sardine**; Payman is now a client. Work underway to **bake Sardine into Payman** so AI agents run fraud checks on every B2B payment instead of **manual approval** (vulnerable to social engineering / deepfake voice).

Thesis: **agentic payments need AI-based fraud tools**; manual gates don’t scale and get socially engineered.

## Tracker read

- **Surface:** Type C / B2B agentic payment ops — not consumer ChatGPT Wallet retail, but same **agent-initiated money movement** risk class.
- Shows agentic fraud is **live**, not theoretical: KYC compromise + open banking account swap + velocity/load anomalies + **AI voice** social engineering.
- Complements Visa AI-fraud stats and Cross River/Skyfire KYA (identity for *retail* checkout). Here the gap is **B2B payee/trust + behavioral fraud** after the agent is “allowed” to pay.
- Pre-approved payees help but don’t stop a compromised principal or swapped funding source.
- Sardine already named in ChatGPT Wallet PSP/fraud partner set (corpus) — now explicit **agent-platform embedding** story.
