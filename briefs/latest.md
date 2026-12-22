# State of Agentic Commerce

**Brief updated:** 2026-12-16  
**Corpus coverage through:** 2026-12-16  
**Sources:**  
- [`sources/2026-12-16-pizzanet-agentic-shopping-lessons.md`](../sources/2026-12-16-pizzanet-agentic-shopping-lessons.md)  
- [`sources/2026-12-16-emarketer-agentic-shopping-2026-report-card.md`](../sources/2026-12-16-emarketer-agentic-shopping-2026-report-card.md)  
- [`sources/2026-12-15-google-gemini-price-monitor-ucp-checkout-calls.md`](../sources/2026-12-15-google-gemini-price-monitor-ucp-checkout-calls.md)  
- [`sources/2026-12-15-payman-sardine-agentic-b2b-fraud-case.md`](../sources/2026-12-15-payman-sardine-agentic-b2b-fraud-case.md)  
- [`sources/2026-12-10-cross-river-skyfire-kya-black-friday-pilot.md`](../sources/2026-12-10-cross-river-skyfire-kya-black-friday-pilot.md)  
- [`sources/2026-12-08-agentic-shopping-vs-agentic-payments-bf.md`](../sources/2026-12-08-agentic-shopping-vs-agentic-payments-bf.md)  
- [`sources/2026-12-06-crc-ai-agentic-commerce-digest.md`](../sources/2026-12-06-crc-ai-agentic-commerce-digest.md)  
- [`sources/2026-12-05-agent-wrong-purchase-liability-intent-ap2.md`](../sources/2026-12-05-agent-wrong-purchase-liability-intent-ap2.md)  
- [`sources/2026-12-05-mckinsey-podcast-ai-first-marketing-agents.md`](../sources/2026-12-05-mckinsey-podcast-ai-first-marketing-agents.md)  
- [`sources/2026-12-01-adyen-agentic-feed-cart-payments.md`](../sources/2026-12-01-adyen-agentic-feed-cart-payments.md)  
- [`sources/2026-12-01-adyen-agentic-klarna-oph-distinction.md`](../sources/2026-12-01-adyen-agentic-klarna-oph-distinction.md)  
- [`sources/2026-12-01-pipe17-agentic-order-operations-onx.md`](../sources/2026-12-01-pipe17-agentic-order-operations-onx.md)  
- [`sources/2026-12-01-aws-agentcore-checkout-stripe-paypal-amazon-pay.md`](../sources/2026-12-01-aws-agentcore-checkout-stripe-paypal-amazon-pay.md)  
- [`sources/2026-11-dc360-agentic-ai-reshaping-ecommerce-sites.md`](../sources/2026-11-dc360-agentic-ai-reshaping-ecommerce-sites.md)  
- [`sources/2026-11-23-klarna-app-and-open-payment-handler-architecture.md`](../sources/2026-11-23-klarna-app-and-open-payment-handler-architecture.md)  
- [`sources/2026-11-23-klarna-adyen-agentic-open-payment-handler.md`](../sources/2026-11-23-klarna-adyen-agentic-open-payment-handler.md)  
- [`sources/2026-11-22-mckinsey-podcast-agentic-risk-isenberg.md`](../sources/2026-11-22-mckinsey-podcast-agentic-risk-isenberg.md)  
- [`sources/2026-11-18-chatgpt-wallet-merchant-checkout.md`](../sources/2026-11-18-chatgpt-wallet-merchant-checkout.md)  
- [`sources/2026-11-16-openai-wallet-plaid-imprint.md`](../sources/2026-11-16-openai-wallet-plaid-imprint.md)  
- [`briefs/competing-protocols.md`](competing-protocols.md)  
- [`briefs/agent-surface-taxonomy.md`](agent-surface-taxonomy.md) — **Type A on-site vs Type B off-site**  
- [`briefs/paxon-gr4vy-adyen-s2s-ecosystem-pitch.md`](paxon-gr4vy-adyen-s2s-ecosystem-pitch.md) — Paxon/Gr4vy/Adyen/OMS S2S pitch

## Snapshot

**Type A** = on-site store chat; **Type B** = off-site agents (ChatGPT/Muse). Type B = **catalog → pay → ops**, with **3→1 inventory truth**. Newest pressure: **dispute evidence** and **agent identity** — not only “can agents pay.”

## From sources

### Adoption & monetization (newest)

- **2026 report card (EMARKETER):** Cyber Week agentic traffic **~150× YoY** (Human Security) vs **5.7%** prefer personal agents; **8%** authorized agent to buy; **~75%** won’t give card to agent. **10%** finish on AI platform vs **69%** on retailer site; **native AI 54.1%** of AI ecommerce (Type A still leads). 2027 = **data readiness** (parseable catalogs, agent rules, measurement). *(2026-12-16)*  
- **PizzaNet analogy:** 1994 web pizza = expose existing POS + HITL phone confirm, no online pay — still “PizzaNet era” for agents (<15% trust independent buy). Lessons: expose backends (API/MCP), pick innovator test markets, build ship-today gaps. *(2026-12-16)*  
- **BFCM hard GMV:** agent orders via **Stripe Link ~$20M** BF→CM vs Stripe ~**$40B** same window prior year — agent *payments* still tiny. Shopify/Stripe AI-channel **growth rates without denominators**. *(2026-12-08)*  
- **Cross River × Skyfire (BF pilot):** **Know Your Agent** tokens → **100%** checkout success vs **45%** without; **5×** faster; identity travels to **issuer**. Vendor-reported controlled live-money pilot — still the clearest A/B that **agent identity fixes checkout failure**. *(2026-12-10)*  
- **Shopping vs payments:** consumer value is problem→solution→search; human Buy often fine. Thompson: AI cart-fill + human click *is* agentic commerce even if it doesn’t “count.” Platforms (Muse) monetize via **checkout take rates** while blocking Muse→ads; AI capex may force in-agent ads later; Instinct prefers merchant take rate over ads. *(2026-12-08)*

### Liability / chargebacks

- **Shopify:** auto **payment authorization records** for AI-generated orders in chargeback packs — spend limits, approvals, **AI assistant identity** when available; AI dispute responses expanding. Practical merchant paper trail vs “I didn’t authorize.” *(CRC 2026-12-06)*  
- **Lunn/AP2 discourse:** intent evidence ≠ who pays; default loss still merchant; no agent-error reason code. *(2026-12-05)*  
- **Amex ACE** remains rare published authorized-but-wrong frame; shopper-facing “you’re covered” still thin. *(prior)*

### Agent identity & non-card rails

- **Visa CLI + Agent Directory:** verify agents with Visa cards; bind to accountable person/biz; Trusted Agent Protocol; paid tasks / OUSD beyond retail checkout. *(CRC 2026-12-06)*  
- **Mastercard × Krungthai / PromptPay:** agentic **A2A** from linked bank accounts via existing merchant infra; 300M+ agent shoppers by 2030 claim. *(CRC 2026-12-06)*  
- **Adyen + Klarna OPH:** first non-card in Adyen Agentic; zero new work if Klarna already via Adyen. *(CRC + prior)*

### Discovery / marketing to agents

- **Gemini (Dec 15):** price-monitor → **Google Pay** checkout (**UCP** on eligible products); Wallet receipts/rewards; agent **calls merchants**; Agent tab. US/CA/AU/KR rollout; UCP also for **YouTube Ads** checkout. *(2026-12-15)*  
- McKinsey CMO playbook: **market to AI agents/LLMs** as a new audience; <10% of marketing orgs scaled AI workflows. *(2026-12-05)*  
- Klarna Search & Compare + Canada One-Time Card — discovery/financing adjacency. *(CRC)*

### Fraud backdrop

- **Payman (B2B agent pay ops):** live fraud attempt — compromised KYC, open-banking account swap, load→immediate spend ($100k), AI **voice** social engineering; refused after call. Embedding **Sardine** so agents run fraud checks vs manual approval. Pre-approved payees ≠ enough. *(2026-12-15)*  
- Visa: AI-accelerated fraud (enumeration +35% YoY; third-party fraud up; scam $1.4B+ 1H26) while some detection offsets losses. *(CRC 2026-12-06)*

### Stack (prior, still core)

- **Adyen Agentic** Feed+Cart+Payments; **Pipe17** inventory/ops truth; **Gr4vy** L2 unless cart façade; **AgentCore** = Type A only.  
- S2S pitch: Adyen agent door → Gr4vy merchant layer → OMS (Pipe17/Manhattan). UI/Wallet = GTM bridge. *(ecosystem pitch brief)*

## Synthesis

1. **Evidence layer is productizing** — Shopify chargeback packs answer the liability debate with artifacts merchants can file, not new law.  
2. **Agent pay ≠ cards** — Klarna OPH + Mastercard PromptPay A2A; orchestration must follow methods, not only Visa/MC tokens.  
3. **Identity moves upstream** — Visa CLI/Directory binds agents to credentials; pairs with S2S “meeting point” control thesis.  
4. **Type B still three layers** — discovery/marketing-to-agents, pay (+APMs/A2A), ops/inventory; 3→1 truth unchanged.

## Gaps / freshness

- Shopify: which AI assistants emit identity into the auth record (unnamed).  
- Visa CLI vs retail Wallet/Agent Pay — overlap vs separate “agent economy” track unclear.  
- Mastercard PromptPay: proposed/partner stage, not global live.

*Ask in chat to add sources or “refresh the brief.”*
