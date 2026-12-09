# Garland Exchange — Business Plan (Draft)

**Status: DRAFT PLANNING DOCUMENT ONLY**
**Date:** 9 December 2026
**Prepared for:** Joel (mrj101-dotcom)
**Project:** Garland Exchange — a real Australian crypto exchange

> **This is not a licence application, not legal advice, and not financial advice. It is not a working real-money system.**
>
> This plan is a draft for discussion and for use with licensed Australian legal, accounting and compliance advisers. It contains **no code that handles real money, no real wallets, no real KYC, and no live trading**.
>
> **Do not take any step toward real trading without licensed Australian legal advice, a registered company, AUSTRAC registration, and (where required) an AFSL. Getting this wrong can be a criminal offence, can attract very large civil penalties, and can leave Joel personally liable.**
>
> The current demo on GitHub (`mrj101-dotcom/Moelzy`, live demo at `https://mrj101-dotcom.github.io/Moelzy/`) is called **Garland Exchange** and is a **demo-only template** — pretend money, simulated prices, no real trading. It must never be used for real money. See §9 and the design plan for why.

## Name note — Garland Exchange (renamed 9 December 2026)

- **Garland Exchange** is the name of the demo/template already built and live on GitHub Pages, and the proposed professional name for the *real* exchange in this plan, chosen by Joel on 9 December 2026. It was formerly Meridian Exchange (renamed after an ASIC check showed Garland Exchange appears available and Meridian Exchange is not available — THE MERIDIAN EXCHANGE registered 28/06/2026), and originally Moelzy Exchange.
- Garland Exchange is **not yet a registered company name, trademark, or domain**. Before using it publicly, Joel must check, with a lawyer and an accountant:
  - ASIC company-name availability and registration as an Australian Pty Ltd
  - Australian trademark availability (IP Australia)
  - Domain availability (e.g. garlandexchange.com.au — Joel to confirm)
  - Whether the name is already used by another financial-services business in Australia
- Do not print, advertise, or represent Garland Exchange as a real exchange until those checks are done and AUSTRAC registration / any required AFSL is in force.

## Contents

1. [Executive summary](#1-executive-summary)
2. [The problem and the opportunity in Australia](#2-the-problem-and-the-opportunity-in-australia)
3. [Product](#3-product)
4. [Target customers and market size](#4-target-customers-and-market-size)
5. [Business model and fees](#5-business-model-and-fees)
6. [Go-to-market](#6-go-to-market)
7. [Operations](#7-operations)
8. [Regulatory roadmap](#8-regulatory-roadmap)
9. [Financials — 3-year projections](#9-financials--3-year-projections)
10. [Risks](#10-risks)
11. [Next steps checklist](#11-next-steps-checklist)
12. [Sources](#12-sources)

---

## 1. Executive summary

Garland Exchange would be an Australian, AUD-first, **spot-only** crypto exchange for Australian retail customers.

- **What it is:** a place for Australians to buy and sell crypto for Australian dollars, with clear fees, Australian support, and Australian dollars held in segregated trust accounts.
- **What it is not, at launch:** not a futures, perpetuals, leverage or margin platform; not a lender; not an adviser; not a bank; not a decentralised exchange.
- **Coins at launch:** mainstream, AU-allowed spot pairs only — see §3.3. No privacy coins, no tokenised stocks.
- **Why now:** Australian crypto adoption is at record levels, while regulation is finally becoming clearer — AUSTRAC VASP registration is mandatory, and the Digital Assets Framework Act 2026 creates a Digital Asset Platform (DAP) regime commencing 9 April 2027. A business that does compliance properly, from day one, has a real opening. A business that cuts corners does not.
- **What already exists:** a working demo/template called Garland Exchange, live on GitHub Pages, in a Binance-style layout, AUD-first, with a live-feeling market, order book, wallet detail pages, Markets, Earn and a Futures page that honestly says futures are disabled in Australia. That demo is a **wireframe and a sales template only** — it must be rebuilt from scratch as a regulated, audited system before any real funds touch it (see the design plan, §7).
- **What it will cost, honestly:** the design plan puts the first year to launch at roughly **A$800,000–$2,500,000+** (indicative only, not quotes). The financials in §9 show that, on the base assumptions in this draft, Garland would still be loss-making in Year 3 and would need roughly **A$2.7 million** of funding to cover cumulative losses to that point. That is the point of this plan: a real exchange needs real capital, funded **before** it takes a dollar of customer money.
- **Timeline:** 12–24 months from a decision to proceed to a public launch, assuming funding is in place, lawyers are engaged early, and no major regulatory delays — see §8. Do not promise customers, investors, or Joel himself a launch date.
- **The gate that matters most:** no real trading until AUSTRAC VASP registration is in force **and** the AFSL / DAP path is confirmed in writing by a licensed Australian lawyer.

**Joel's decision still to make:** whether to pursue Garland as a serious, funded business — or to keep the Garland demo as the freelance template for now. Both are valid. They are different projects, with different costs. This plan is written so Joel can make that decision with his eyes open.

---

## 2. The problem and the opportunity in Australia

### 2.1 The problem

Australians who want to buy crypto face a market that is confusing, uneven, and often not built for them:

- **Global platforms, not Australian ones.** The biggest exchanges are global. Their AUD pairs, support hours, bank-transfer options and fee disclosure are often an afterthought. Some products available overseas — futures, perpetuals, tokenised stocks — are not available to Australian retail customers at all, which confuses people about what they can and cannot do here.
- **Bank friction is rising.** In the Independent Reserve Cryptocurrency Index (IRCI) 2026, 30% of investors said their bank had prevented them from buying crypto or delayed sending money to a crypto exchange, up from 19.3% in 2025. An Australian exchange that works properly with Australian banks, PayID and clear deposit limits has a real practical advantage — but banking is also one of the hardest parts to get right (see §10).
- **Trust is the scarce resource.** Crypto has had hacks, collapses, misleading marketing and unlicensed operators. Australians are more likely to trust an exchange that is AUSTRAC-registered, transparent about fees and custody, publishes proof of reserves, and answers support in Australian business hours — and that does not promise returns it cannot guarantee.
- **Compliance is now a moat, not a burden.** From 31 March 2026 the AUSTRAC regime expanded to crypto-to-crypto exchange and custody, and from 9 April 2027 the Digital Assets Framework creates DAP licensing. Businesses that cannot meet those standards will have to stop or shrink. Businesses that can meet them, properly, will be the ones banks, custodians and customers will work with.

### 2.2 The opportunity

- **Adoption is at record levels** — see §4. One in three Australians now owns crypto, and more than half of 25–34 year olds do.
- **Regulatory clarity is arriving.** 51% of Australians in the IRCI 2026 said the passage of the Digital Assets Framework Bill would increase their confidence in using crypto exchanges, and 67% now view Bitcoin as a legitimate financial asset.
- **The gap Garland would fill:** a plain, honest, Australian spot exchange — AUD-first, no confusing overseas products, no leverage for retail, clear fees shown before you confirm, segregated customer funds, and support that actually answers. Not the biggest exchange. The clearest one.
- **What Garland would not try to be:** it would not try to out-feature Binance on day one, out-spend the big incumbents on marketing, or win on the lowest fee alone. It would win on trust, clarity, Australian service, and doing the unglamorous compliance work properly.

### 2.3 Why a demo already exists — and what it proves

The Garland demo proves Joel can ship a realistic, Binance-style trading front end that looks and feels live. That is useful in three ways:

1. As a **wireframe** for what the real Garland front end should look like.
2. As a **freelance template to sell** — a separate, valid business in its own right.
3. As a **demonstration to advisers, custodians, banks and potential partners** of what Joel is aiming for — with the demo-only nature made clear every time.

It proves nothing about custody, matching, ledgers, KYC or licensing. Those must be built separately, by a team, with lawyers and auditors involved from the start.

---

## 3. Product

### 3.1 What Garland would offer at launch

| Feature | At launch? | Notes |
|---|---|---|
| Spot trading — buy/sell crypto for AUD | **Yes** | Market and limit orders, on a real order book with real customer orders. Price-time priority matching. |
| Crypto-to-crypto trading | **Yes** | e.g. BTC/ETH, subject to liquidity and legal advice. |
| AUD deposits — PayID and bank transfer | **Yes** | PayID for near-instant smaller deposits; bank transfer for larger. AUD held in segregated trust accounts, reconciled daily. |
| AUD withdrawals to a linked Australian bank account | **Yes** | In the customer's own name only — no third-party deposits or withdrawals. |
| Crypto withdrawals to whitelisted addresses | **Yes** | 24–48 hour delay on a new address, 2FA + email confirmation, manual review for large withdrawals. |
| Wallets — in-app, with per-coin detail | **Yes** | Balances, transactions, deposit/withdraw, demo address replaced by real addresses with proper key management (see design plan §3.4). |
| Markets page, watchlists, price alerts | **Yes** | Live prices, 24h change, volume, market cap. |
| Portfolio and trade history, CSV export | **Yes** | Exportable transaction history for tax (ATO: every disposal is a CGT event). |
| Mobile app (iOS / Android) | **Yes, or Phase 2** | Most retail customers trade on mobile. If not at launch, it must be in the first year. A web-only launch is a real limitation — decide this with the CTO, not after launch. |
| Public API | **Phase 2** | API keys, IP whitelisting, rate limits, gated behind the same KYC and security as the web app. |
| Earn / staking | **Later, only with separate legal advice** | See §3.4. Not at launch. |
| Futures, perpetuals, leverage, margin | **No — out of scope** | Not available to Australian retail customers; adds a whole extra layer of licensing, risk and consumer-protection obligations. |
| Tokenised stocks / securities | **No — out of scope** | Financial products with their own licensing issues. |
| Crypto lending / fixed-yield "earn" | **No — out of scope at launch** | ASIC has treated fixed-yield digital-asset products as financial products (Block Earner High Court decision, June 2026). |

### 3.2 How it would feel to use

The Garland demo is the visual reference: Binance-style dark theme, top ticker bar, market list on the left, candlestick chart in the centre, order book on the right, buy/sell panel, and portfolio / orders below. The real Garland front end should keep that layout, in Australian English, with all prices in AUD, fees shown **before** the customer confirms an order, and risk warnings in plain language — not hidden in fine print.

The customer journey is: signup → KYC → AUD deposit → buy/sell → withdraw, with support at every step. Full detail is in the design plan, §6.

### 3.3 Coins to list at launch — DRAFT PROPOSAL

**These are draft proposals for Joel and his lawyer to choose, not a decided list.** Every coin must pass a listing review (legal, AML/CTF, liquidity, custody, and technical) before it is listed, and the list must be re-checked with a lawyer.

**Proposed at launch (AU-allowed spot only):**

| Pair | Why it is proposed |
|---|---|
| BTC/AUD | Bitcoin — held by 70% of Australian crypto investors (IRCI 2025). The anchor pair. |
| ETH/AUD | Ethereum — held by ~30% of Australian crypto investors. |
| SOL/AUD | Solana — third most popular coin for Australians in 2026, overtaking Dogecoin and XRP. |
| XRP/AUD | XRP — held by 15.1% of Australian crypto investors (2025). |
| ADA/AUD | Cardano — held by 10.2% of Australian crypto investors (2025). |
| DOGE/AUD | Dogecoin — held by 17.3% of Australian crypto investors (2025). |
| USDT/AUD, USDC/AUD | Stablecoins — for trading pairs and for customers who want a dollar-pegged holding. Stablecoins can be financial products under INFO 225 — **legal advice required before listing**. |
| BNB/AUD, LINK/AUD, AVAX/AUD, DOT/AUD, LTC/AUD, BCH/AUD, NEAR/AUD, TRX/AUD, XLM/AUD | Mainstream, liquid coins already available to Australian retail customers on Binance Australia. Each needs its own listing review. |

**Proposed later (subject to separate review):** KAS, HBAR, SHIB, MORPHO, MemeCore and other smaller coins — only after liquidity, custody and AML/CTF review, and only if there is real customer demand.

**Never at launch:**
- **Monero (XMR)** — privacy coin, delisted / not traded on Binance, high AML/CTF risk.
- **ZetaChain (ZETA)** — Binance Alpha only, not listed for Australian trading.
- **Tesla token (TSLAB)** — tokenised stock, not available to Australian Binance accounts.

### 3.4 Earn / staking — later only, with separate legal advice

Staking is **not** in scope at launch. The design plan notes that ASIC's INFO 225 (updated December 2025) treats certain staking arrangements as financial products, and the Block Earner decision (June 2026) treated a fixed-yield digital-asset product as a financial product.

If Garland ever offers staking or an earn product, it needs:
- A separate legal opinion on whether that product is a financial product and what licence / disclosure it needs
- A separate risk assessment, and a separate decision by the board
- Clear disclosure that staking rewards are not guaranteed, that staked assets carry risks (including slashing, lock-ups, and counterparty risk), and that rewards are ordinary income for tax when received

Do not promise a staking APY in marketing, and do not list an earn product to win customers before the legal position is settled.

---

## 4. Target customers and market size

### 4.1 Target customers

**Primary — Australian retail crypto buyers, aged 25–44:**
- Already own crypto or are considering it, and want an Australian exchange they can trust.
- Buy in AUD, mostly in amounts under A$500 a month (62% of investors in the IRCI 2026 invest less than $500 a month), with a growing minority investing $500–$10,000 a month (29% in 2026, up from 20% in 2025).
- Value clear fees, Australian support, and knowing their AUD is held in a segregated trust account.
- Most are men (43.2% of men own crypto in 2025, vs 21.9% of women) — but the fastest growth opportunity is among women and older Australians, who are currently under-served.

**Secondary — self-managed super fund (SMSF) trustees and longer-term holders:**
- ATO data published in 2025 showed SMSF crypto holdings had reached approximately A$3.02 billion. SMSF customers need tax summaries, proof of reserves, and custody they can trust. They are a later segment, not a launch segment — they will ask harder questions, and Garland must be ready to answer them.

**Not target customers (at launch):**
- Overseas customers, high-frequency / institutional traders, or anyone who wants leverage, futures, or privacy coins. Saying no to those customers is part of the plan.

### 4.2 Market size in Australia — what the figures actually say

**Read this section with care: different sources measure different things, and their forecasts disagree with each other. Treat every forecast as uncertain.**

| Figure | Source | What it means |
|---|---|---|
| **33% of Australians now own crypto (2026), up from 31% in 2025 and 27.5% in 2024** | Independent Reserve Cryptocurrency Index (IRCI) 2026, survey of 2,000+ Australians | Record adoption. 95% of Australians are aware of crypto. 53% of people aged 25–34 own crypto. |
| **~6.2 million Australian adults own or have owned crypto (2025)** | IRCI 2025, based on Australian census data | The 2025 figure (31%) implies ~6.2 million adults. The 2026 figure (33%) would imply more, but do not extrapolate a precise number from a survey percentage without a proper population base. |
| **Bitcoin held by 70% of Australian crypto investors; Ethereum ~30%; Dogecoin 17.3%; XRP 15.1%; Solana 12.3%; Cardano 10.2% (2025)** | IRCI 2025 | Bitcoin is the anchor. Solana overtook Dogecoin and XRP as third most popular in 2026. |
| **Australian crypto exchange market: USD 1,237.0 million in 2025, projected USD 9,506.4 million by 2034, CAGR 24.67% (2026–2034)** | IMARC Group, *Australia Cryptocurrency Exchange Market* | An analyst forecast, not a fact. Treat the 2034 figure with scepticism — it implies very fast growth for nine years. |
| **Cryptocurrency Exchanges industry in Australia: A$587.2 million market size in 2026, down 4.5% in 2026, up 23.8% in 2025, –15.2% CAGR 2021–2026** | IBISWorld, *Cryptocurrency Exchanges in Australia* | A different measure (industry revenue, not total market value) and a different story — volatile, and down over 2021–2026 despite the 2025 rebound. The two sources do not agree, because they measure different things. |
| **427 digital currency exchange registrations with AUSTRAC as of April 2025; 417 active in early 2025** | AUSTRAC, via Claight analysis of AUSTRAC releases | The market is crowded with registered exchanges — but AUSTRAC has since cleaned up the register, removing businesses that appeared to no longer be trading. Registration alone is not a competitive advantage. |
| **Statista (via secondary sources): Australian crypto market revenue ~A$1.2 billion by end of 2026, user base ~11.16 million (~41% of population)** | Statista 2025 Crypto Market Outlook, as reported in secondary sources | A forecast from a secondary source, not verified from Statista directly. Do not rely on the 11.16 million figure — it is much higher than the IRCI's ~6.2 million adults, and the two surveys count different things. |

**What Joel should take from this:**
- The customer base is real and growing — roughly one in three Australians now owns crypto, and awareness is 95%.
- The market is **crowded and competitive** — hundreds of AUSTRAC-registered exchanges, plus large global platforms operating in Australia.
- Revenue forecasts disagree wildly. Do not build a business plan that depends on the most optimistic forecast being right.
- The honest opportunity is not "the market is huge, so we will win". It is: "the market is large, crowded, and mistrusted — a small, honest, Australian exchange that does compliance properly can win a small, loyal share of it."

### 4.3 Competition

- **Large Australian incumbents:** Independent Reserve, Swyftx, CoinSpot, BTC Markets, Digital Surge — established, AUSTRAC-registered, with large customer bases and banking relationships. Garland would not out-spend them.
- **Global platforms in Australia:** Binance Australia, Kraken, Coinbase — large, liquid, and with global brand recognition, but with products (futures, tokenised stocks) that are not available to Australian retail customers, and with support that is not Australian-first.
- **Small / niche exchanges:** many of the 400+ AUSTRAC-registered exchanges are small, inactive, or niche. Some will close as regulation tightens — which is an opportunity for a compliant new entrant, and a warning about how hard it is to survive.
- **Garland's edge, if it has one:** Australian, AUD-first, spot-only, clear fees, segregated funds, proof of reserves, Australian support, and no confusing overseas products. That edge only works if it is true — and if customers can verify it.

---

## 5. Business model and fees

### 5.1 How Garland would make money

| Revenue stream | How it works | At launch? |
|---|---|---|
| **Trading fees (maker / taker)** | A percentage of each trade, charged in AUD. See §5.2. | **Yes — the main revenue stream.** |
| **Withdrawal fees** | A flat fee (or network cost pass-through) for crypto withdrawals, and a small fee or free AUD withdrawals depending on the method. | **Yes — small, transparent.** |
| **Spread (if Garland acts as broker on some pairs)** | If Garland sells crypto from its own inventory on some pairs, the difference between buy and sell price. Must be disclosed — do not hide a spread inside a "zero fee" claim. | **Only if the model is a broker on those pairs, and only with legal advice.** |
| **Listing fees** | Charging a project to list its token. | **No at launch.** Listing fees create conflicts of interest and regulatory questions. Revisit only with legal advice. |
| **Staking / earn spread** | Keeping a share of staking rewards. | **Later only, with separate legal advice — see §3.4.** |
| **Subscription / premium features** | e.g. advanced charting, API access, lower fees for high-volume traders. | **Later.** Do not charge for features that should be free at launch. |
| **Interest on customer AUD** | Interest earned on AUD held in trust accounts. | **No — customer AUD is held in segregated trust accounts for customers, not as Garland's income.** Any interest treatment must be agreed with a lawyer and disclosed. Do not assume this is revenue. |

### 5.2 Fees — DRAFT PROPOSALS ONLY

**These fees are draft proposals for Joel to choose, not decided fees. They are illustrative, for the financials in §9. Do not publish them, and do not promise them to customers, until a lawyer and an accountant have reviewed them.**

| Fee | Draft proposal | Notes |
|---|---|---|
| Taker fee (market orders) | **0.30%** of trade value | In line with the base-case assumption in §9. Australian exchanges typically charge 0.1%–0.6% depending on volume tier. |
| Maker fee (limit orders that add liquidity) | **0.10%** of trade value | Lower than taker, to encourage limit orders and a healthy order book. |
| Blended effective fee (used in §9) | **0.30%** (base case) | A simplification: it assumes most volume is taker volume. The real blended rate depends on the maker/taker mix. |
| Volume tiers | **To be decided** — e.g. lower fees above A$100,000/month traded | Volume tiers reward larger traders, but must be published clearly and applied consistently. |
| AUD deposit — PayID | **Free** (draft) | PayID costs Garland a small amount per transaction — budget for it. |
| AUD deposit — bank transfer | **Free** (draft) | Bank transfer is cheap for Garland. Do not charge for it at launch. |
| AUD withdrawal — bank transfer | **Free** (draft) | Or a small flat fee if bank costs require it. Decide with the accountant. |
| Crypto withdrawal | **Network fee only, at cost** (draft) | Pass through the actual blockchain network fee, shown before the customer confirms. Do not mark it up silently. |
| Account / inactivity fees | **None** | Do not charge customers for having an account or for not trading. |

**Fee principles, to be kept in every version:**
- Fees are shown **before** the customer confirms an order — never after.
- No hidden spread inside a "zero fee" or "free trading" claim.
- Fees are published on the website, in AUD, and any change is notified in advance.
- No fee for a service that is not actually provided.

### 5.3 Unit economics — why volume matters

Trading fees are a percentage of volume, so revenue depends on **how much** customers trade, not just how many customers Garland has. A customer who buys A$100 of Bitcoin once and holds it generates about A$0.30 in fees at 0.30% — not enough to cover the cost of verifying them, supporting them, and keeping their funds safe.

That is why the financials in §9 assume an average trading volume per active customer, and why Garland needs either:
- A large number of customers, **or**
- A smaller number of customers who trade regularly,

— and why customer acquisition cost must be kept low. If it costs A$200 to acquire a customer who generates A$50 a year in fees, Garland loses money on every customer. That maths must be checked before spending on marketing.

**[PLACEHOLDER — Joel to fill in with his accountant:]**
- Actual customer acquisition cost (CAC) target: A$___ per verified customer
- Target average revenue per customer per year: A$___
- Target payback period on CAC: ___ months

---

## 6. Go-to-market

### 6.1 How Garland would reach customers — honestly

**No promises of returns. No "guaranteed" anything. No targeting of vulnerable people. No misleading claims about licensing.**

| Channel | What it would involve | Notes |
|---|---|---|
| **Word of mouth and community** | Australian crypto community, local meetups, Queensland / Sunshine Coast networks Joel already has. | The cheapest and most trusted channel. Start here. |
| **Content and education** | Plain-English guides: how to buy Bitcoin in Australia, how tax works (CGT), how to keep crypto safe, what AUSTRAC registration means. | Education builds trust and helps with SEO. It must not be investment advice — every guide needs a disclaimer, and no "best coin" recommendations. |
| **Search and social (organic)** | Website, blog, and social media, with clear risk warnings on every post. | Social-media marketing must comply with the same rules as any other advertising — see design plan §5.5. |
| **Paid advertising** | Only after launch, only with a clear budget and a measurable CAC, and only on platforms that allow crypto advertising in Australia. | Paid ads are expensive and heavily restricted for crypto. Do not budget for paid ads as the main channel. |
| **Referrals** | A referral program that pays a small, disclosed reward for bringing a verified customer — not for bringing trading volume. | Referral rewards must be disclosed, must not encourage excessive trading, and must be checked with a lawyer (they can be a financial product issue if structured badly). |
| **Partnerships** | Accountants, financial advisers (who do not receive commissions for referrals without disclosure), SMSF advisers, and Australian fintechs. | Partnerships take time and require written agreements. Do not pay undisclosed commissions. |

### 6.2 Launch sequence

1. **Soft launch (invite-only, 1–3 months):** a small number of customers, low limits, close monitoring, daily reconciliation. Fix issues before scaling. The gate is: soft launch stable for at least 4 weeks, no material incidents, reconciliation clean.
2. **Public launch:** only after the soft-launch gates are passed, support is staffed, and the incident-response plan has been tested.
3. **Growth:** add coins, add the mobile app (if not at launch), add API access — one thing at a time, each with its own legal and security review.

### 6.3 What Garland would say — and what it would never say

**Say:** "Garland Exchange is AUSTRAC-registered. Your AUD is held in a segregated trust account. Fees are shown before you confirm. Here is our proof of reserves."

**Never say:** "Guaranteed returns", "risk-free", "government approved", "ASIC licensed" (unless it actually is, and then only in the exact terms the licence allows), "the best coin to buy", or "you will make money".

---

## 7. Operations

### 7.1 Team — roles needed

From the design plan, §8.1. A real exchange is not a one-person project.

| Role | Why it is needed |
|---|---|
| **Founder / CEO (Joel)** | Strategy, fundraising, overall accountability. Cannot also be the AMLCO, the CTO, and the compliance officer. |
| **AML/CTF Compliance Officer (AMLCO)** | Legally required. Designs and runs the AML/CTF program, files reports, liaises with AUSTRAC. Must be Australian-resident, fit and proper, resourced. |
| **Responsible Manager(s) (for AFSL)** | Fit-and-proper individuals with relevant financial-services experience, approved by ASIC. |
| **CTO / Head of Engineering** | Owns the architecture, matching engine, and wallet service. Must have experience building high-availability, high-security financial systems. |
| **Security lead / CISO** | Owns security, audits, penetration testing, incident response. |
| **Backend engineers (2–4)** | Matching engine, ledger, wallet service, APIs. |
| **Frontend engineers (1–2)** | Web and mobile apps. |
| **DevOps / infrastructure (1)** | Cloud, CI/CD, monitoring, backups, disaster recovery. |
| **Compliance analyst(s) (1–2)** | KYC reviews, transaction monitoring, SMR drafting, AUSTRAC reporting. |
| **Customer support (1–2 to start)** | Support, complaints, account-security issues. |
| **Australian financial-services lawyer** | Licensing, DAP/TCP, disclosure, ongoing advice. Engaged from day one. |
| **Accountant / tax adviser** | Company tax, GST, ATO reporting. |
| **External auditor (security)** | Independent security audit and penetration testing. |
| **External auditor (financial)** | Financial audit, proof of reserves, AFSL audit requirements. |
| **Insurance broker** | Crime, specie, cyber, professional-indemnity insurance. |

Many roles can be outsourced or part-time at first (e.g. a compliance consultancy acting as AMLCO, a law firm on retainer, a custodian handling wallets) — but **accountability cannot be outsourced**. AUSTRAC and ASIC will hold Garland's directors responsible.

**[PLACEHOLDER — Joel to fill in:]**
- Who would be the AMLCO? Name: ___
- Who would be the Responsible Manager(s)? Name(s): ___
- Who would be the CTO? Name: ___
- Which roles would be outsourced, and to whom? ___

### 7.2 Custody

Plan for a **hybrid** model (design plan §3.4): a third-party custodian as the primary cold-storage provider, and Garland-operated hot wallets only for small, capped amounts for day-to-day withdrawals.

- **Cold storage (95%+ of assets):** offline, air-gapped, HSMs, geographically distributed, multi-signature (e.g. 3-of-5) or MPC threshold signing. No internet access.
- **Warm storage (small %):** HSMs, online but strictly controlled, used to top up hot wallets.
- **Hot wallets (minimal, capped):** online, for same-day withdrawals only, capped at a small percentage and a fixed AUD amount.
- **Segregation:** customer crypto segregated from company crypto, traceable in the ledger.
- **Proof of reserves:** Merkle-tree attestations with independent auditor attestation, published regularly.

Get quotes from 2–3 custodians early — their requirements will shape the architecture.

### 7.3 KYC vendor, banking, and support

- **KYC vendor:** electronic identity verification (Australian driver licence, passport, Medicare), biometric / liveness check, sanctions and PEP screening, ongoing monitoring. Get quotes from 2–3 vendors. Per-check fees are typically A$2–$10, plus monthly minimums.
- **Banking:** PayID and bank transfer via an Australian bank. Banks will do their own due diligence and will ask for AUSTRAC registration and the AML/CTF program before opening an account. **Do not assume a bank account is easy to get.** Start banking conversations early, in parallel with licensing.
- **Support:** in-app chat / ticket, Australian business-hours coverage to start, 24/7 for security incidents. Phone support for account-security issues. Complaints process with IDR timeframes and AFCA details (if AFSL-licensed).

### 7.4 Technology — what the real platform is built from

Summarised from the design plan, §3. The demo is **not** the architecture.

- Matching engine: deterministic, in-memory, audited, price-time priority, separate from the web server.
- Ledger: double-entry, every cent / satoshi accounted for, the source of truth for balances.
- Wallet service: hot / warm / cold, signing via HSMs / MPC.
- Databases: PostgreSQL (or equivalent), replicated, encrypted, point-in-time recovery, separate schemas for trading, accounts and compliance.
- Infrastructure: cloud in Australian regions (Sydney), multi-availability-zone, infrastructure-as-code, TLS 1.3 everywhere, secrets in a secrets manager / HSM — never in code or GitHub.
- Market data: proper feeds with fallbacks, plus Garland's own order-book prices. CoinGecko's public API is for the demo only.

---

## 8. Regulatory roadmap

**This section is a summary. The full detail is in the design plan, §2, and the AUSTRAC checklist. It is not legal advice.**

### 8.1 The two tracks

| Track | Regulator | What it covers |
|---|---|---|
| AML/CTF | AUSTRAC | Who you are, who your customers are, how you detect and report money laundering / terrorism financing. |
| Financial services licensing | ASIC | Whether what you offer is a financial service / financial product, and whether you need an AFSL. |

Being compliant on one track does not make you compliant on the other.

### 8.2 AUSTRAC VASP registration — mandatory, before you start

- Garland must be registered with AUSTRAC as a VASP **before** it provides any registrable virtual asset service. It is illegal to provide those services unregistered.
- Registration covers fiat-to-crypto, crypto-to-crypto, custody, and transfers — Garland would be providing at least three of those.
- Process: enrol through AUSTRAC Online, then apply for registration. AUSTRAC may take up to 90 days; third-party guides report 6 weeks to 6 months in practice.
- The transitional window for newly regulated services (applied before 29 July 2026) has passed for a new applicant. Garland must wait for approval.
- Registration lasts 3 years, must be renewed, and changes must be notified within 14 days.
- Full checklist: `AUSTRAC-REGISTRATION-CHECKLIST.md` in the same folder as this plan.

### 8.3 AFSL / Digital Assets Framework — very likely required

- Under the *Corporations Act 2001*, providing financial services in Australia requires an AFSL, unless an exemption applies.
- ASIC INFO 225 (updated December 2025) says certain stablecoins, wrapped tokens, tokenised securities, staking arrangements and digital-asset wallets can be financial products.
- ASIC's no-action position expired — the AFSL lodgement deadline was **30 June 2026**. A new business cannot rely on it.
- The *Corporations Amendment (Digital Assets Framework) Act 2026* received Royal Assent on 8 April 2026 and **commences 9 April 2027**, with a 6-month transition to 9 October 2027. It creates Digital Asset Platforms (DAP) and Tokenised Custody Platforms (TCP) as financial products requiring an AFSL. A spot exchange that holds customer tokens **is a DAP**.
- Narrow de minimis exemption: no single customer holds more than **A$5,000** with the platform **and** annual transaction volume stays below **A$10 million**. This is not a business model — do not design around it without legal advice.
- Routes: (A) authorised representative of an existing AFSL holder — fastest and cheapest, if a suitable licensee will take Garland on; (B) own AFSL — the proper long-term route, months and expensive; (C) acquire an existing AFSL holder — not a shortcut around ASIC scrutiny.
- **Plan for an AFSL from the start. Do not plan to launch without one and "sort it out later".**

### 8.4 Timeline and gates

| Phase | Duration | Gate — do not proceed until… |
|---|---|---|
| **0. Decision & advice** | 1–2 months | Legal opinion received; funding identified; Joel understands costs and risks. |
| **1. Company & licensing** | 3–6 months | AUSTRAC registration lodged; AFSL path confirmed in writing. Banking conversations started. |
| **2. Build (core platform)** | 6–12 months | Core platform built in a test environment; no customer funds yet. |
| **3. Audit & testing** | 2–4 months | Audit passed; insurance in place; all material findings fixed. |
| **4. Regulatory approval** | Variable, overlaps 1–3 | **Both** AUSTRAC registration and AFSL (or authorised-representative arrangement) in force. |
| **5. Soft launch** | 1–3 months | Soft launch stable for at least 4 weeks; no material incidents; reconciliation clean. |
| **6. Public launch** | Ongoing | Soft-launch gates passed; support staffed; incident-response plan tested. |

**Total: 12–24 months from a decision to proceed to a public launch**, assuming funding is in place and no major regulatory delays. A realistic, lawful launch is a **2027** project — and the regulatory landscape will have changed by then.

**The gate that matters most:** no real trading until AUSTRAC registration is in force **and** the AFSL / DAP path is confirmed in writing.

---

## 9. Financials — 3-year projections

> **All figures in this section are ILLUSTRATIVE ASSUMPTIONS, not forecasts, not quotes, and not Joel's actual finances. Do not present them to a bank, investor, or regulator as if they were decided or verified.**
>
> They are built from the assumptions in §9.1, using the cost range in the design plan (A$800,000–$2,500,000+ first year, indicative). Joel must replace every assumption with real quotes and real numbers, with an accountant, before relying on this section for any decision.
>
> Year 1, Year 2 and Year 3 are the first three full years **after** a public launch. Pre-launch costs are shown separately as Year 0. If launch is in 2027, Year 1 is roughly 2028 — but the timeline depends on licensing, so do not fix calendar years until the legal opinion is in.

### 9.1 Assumptions — labelled, so Joel can change them

| Assumption | Low | Base | High |
|---|---|---|---|
| Verified customers at end of year — Year 1 / Year 2 / Year 3 | 800 / 3,000 / 7,000 | 2,000 / 8,000 / 20,000 | 5,000 / 18,000 / 45,000 |
| Share of customers who trade in a given month (active traders) | 50% | 60% | 65% |
| Average trading volume per active trader per month | A$1,500 | A$2,500 | A$3,500 |
| Blended effective trading fee (maker/taker mix) | 0.20% | 0.30% | 0.35% |
| Other revenue (withdrawal fees, etc.) as a share of trading-fee revenue | 10% | 15% | 15% |
| Operating costs — Year 1 / Year 2 / Year 3 | A$700,000 / A$800,000 / A$900,000 | A$900,000 / A$1,100,000 / A$1,400,000 | A$1,200,000 / A$1,500,000 / A$1,800,000 |
| Pre-launch costs (Year 0: legal, licensing, build, audit, before any revenue) | A$800,000 | A$1,200,000 | A$1,800,000 |

**How revenue is calculated (same formula in every scenario):**
Annual trading volume = verified customers × active share × average monthly volume per active trader × 12
Trading-fee revenue = annual trading volume × blended fee
Total revenue = trading-fee revenue × (1 + other-revenue share)
Profit / (loss) = total revenue − operating costs

**What is NOT in these numbers:**
- No funding amount is assumed — Joel's actual funding is a **[PLACEHOLDER]** and must be filled in with an accountant.
- No customer acquisition cost is assumed separately — it is inside operating costs, which is a simplification. Get a real CAC figure before relying on this.
- No interest on customer funds, no listing fees, and no staking revenue are assumed.
- No tax is calculated. Get tax advice.
- No allowance is made for a hack, a regulatory fine, a bank closure, or a major incident — any of which could change these numbers completely.

### 9.2 Low scenario — slow growth, low volumes

| | Year 1 | Year 2 | Year 3 |
|---|---|---|---|
| Verified customers | 800 | 3,000 | 7,000 |
| Annual trading volume | A$7,200,000 | A$27,000,000 | A$63,000,000 |
| Trading-fee revenue | A$14,400 | A$54,000 | A$126,000 |
| Other revenue | A$1,440 | A$5,400 | A$12,600 |
| **Total revenue** | **A$15,840** | **A$59,400** | **A$138,600** |
| Operating costs | A$700,000 | A$800,000 | A$900,000 |
| **Profit / (loss)** | **(A$684,160)** | **(A$740,600)** | **(A$761,400)** |
| Cumulative cash position (after A$800,000 pre-launch) | (A$1,484,160) | (A$2,224,760) | **(A$2,986,160)** |

### 9.3 Base scenario — moderate growth

| | Year 1 | Year 2 | Year 3 |
|---|---|---|---|
| Verified customers | 2,000 | 8,000 | 20,000 |
| Annual trading volume | A$36,000,000 | A$144,000,000 | A$360,000,000 |
| Trading-fee revenue | A$108,000 | A$432,000 | A$1,080,000 |
| Other revenue | A$16,200 | A$64,800 | A$162,000 |
| **Total revenue** | **A$124,200** | **A$496,800** | **A$1,242,000** |
| Operating costs | A$900,000 | A$1,100,000 | A$1,400,000 |
| **Profit / (loss)** | **(A$775,800)** | **(A$603,200)** | **(A$158,000)** |
| Cumulative cash position (after A$1,200,000 pre-launch) | (A$1,975,800) | (A$2,579,000) | **(A$2,737,000)** |

**Reading the base case honestly:** even with 20,000 customers in Year 3, Garland would still be loss-making in that year, and would need about **A$2.7 million** of funding to cover cumulative losses to the end of Year 3. Break-even would be in Year 4 or later, on these assumptions — and only if growth continues. That is normal for a regulated exchange, and it is why funding must be secured **before** launch, not hoped for after it.

### 9.4 High scenario — fast growth, higher volumes

| | Year 1 | Year 2 | Year 3 |
|---|---|---|---|
| Verified customers | 5,000 | 18,000 | 45,000 |
| Annual trading volume | A$136,500,000 | A$491,400,000 | A$1,228,500,000 |
| Trading-fee revenue | A$477,750 | A$1,719,900 | A$4,299,750 |
| Other revenue | A$71,662 | A$257,985 | A$644,962 |
| **Total revenue** | **A$549,412** | **A$1,977,885** | **A$4,944,712** |
| Operating costs | A$1,200,000 | A$1,500,000 | A$1,800,000 |
| **Profit / (loss)** | **(A$650,588)** | **A$477,885** | **A$3,144,712** |
| Cumulative cash position (after A$1,800,000 pre-launch) | (A$2,450,588) | (A$1,972,702) | **A$1,172,010** |

**Reading the high case honestly:** the high case only turns profitable in Year 2 and only turns cumulatively positive in Year 3 — and it assumes 45,000 customers and over A$1.2 billion in annual trading volume, which would make Garland a significant Australian exchange. Do not plan on the high case. Plan on the base case, fund for the low case, and treat the high case as a bonus.

### 9.5 Funding need — the number Joel must face

| Scenario | Funding needed to cover cumulative losses to end of Year 3 |
|---|---|
| Low | ~A$3.0 million |
| Base | ~A$2.7 million |
| High | ~A$2.5 million to the lowest point (end of Year 1), then self-funding |

**[PLACEHOLDERS — Joel to fill in with an accountant and a lawyer:]**
- Total funding Joel has identified / can raise: A$___
- Source of funding (personal funds, investors, loans — each with its own legal issues): ___
- Funding already committed in writing: A$___
- Runway if revenue is zero for the first 12 months after launch: ___ months
- What happens if funding runs out mid-build? (This must have an answer before building starts.)

**Do not start building the real platform until funding is identified and the AUSTRAC / AFSL path is confirmed in writing.** Running out of money mid-build, with no revenue, is the most common reason crypto startups fail.

### 9.6 Sensitivity — what moves the numbers most

- **Trading volume per customer** matters more than customer numbers. A customer who trades A$500 a month generates about A$18 a year in fees at 0.30%. A customer who trades A$5,000 a month generates about A$180 a year. Garland needs active traders, not just signups.
- **Fee rate** matters, but raising fees to cover costs will lose customers to cheaper competitors. Do not assume a higher fee without testing whether customers will pay it.
- **Operating costs** are the most controllable number in this plan. Every dollar of fixed cost (staff, compliance, insurance, custody) must be justified before it is committed.
- **Customer acquisition cost** is not shown separately in §9.1. If it costs A$200 to acquire a customer who generates A$50 a year in fees, Garland loses money on every customer, however fast it grows.

---

## 10. Risks

| Risk | What it means for Garland | How the plan mitigates it (not eliminates it) |
|---|---|---|
| **Regulatory risk** | The law changes — it did in 2026, and the DAF Act commences in April 2027. A product lawful today may need a licence tomorrow. | Lawyer engaged from day one; plan for an AFSL from the start; no launch without registration/licence in force; monitor ASIC/AUSTRAC guidance. |
| **Banking risk** | Banks may refuse or close accounts. Without a bank account, Garland cannot take AUD deposits. 30% of investors in IRCI 2026 reported bank blocks/delays. | Start banking conversations early, in parallel with licensing; be honest about what Garland is; have more than one banking relationship if possible. |
| **Security risk** | A hack or insider theft can lose customer funds and destroy the business overnight. | HSMs, multi-sig/MPC, 95%+ cold storage, audits, pen-testing, SOC 2 / ISO 27001, bug bounty, 24/7 monitoring, incident-response plan, insurance. |
| **Custody risk** | A custodian failure, a key loss, or a smart-contract bug can lose funds permanently. | Hybrid custody, due diligence on custodians, proof of reserves, key-holder rotation, recovery drills. |
| **Funding risk** | Running out of money mid-build, with no revenue. The most common reason crypto startups fail. | Fund before building; base case needs ~A$2.7m to end of Year 3; do not start building until funding is identified. |
| **Competition risk** | Large incumbents (Independent Reserve, Swyftx, CoinSpot, Binance Australia) have scale, liquidity and brand. | Do not compete on price or features alone. Compete on trust, clarity, Australian service, and compliance. |
| **Market risk** | Crypto prices are volatile; trading volumes fall in a bear market, and so does fee revenue. | Do not hold customer crypto as Garland's own asset; do not trade against customers; keep costs flexible where possible. |
| **Reputational risk** | One incident — a hack, a regulatory action, a customer-funds issue — can end the business. | Honest marketing, proof of reserves, public status page, prompt incident communication, AFCA membership. |
| **Key-person risk** | The business depends on Joel and a small number of key people (AMLCO, CTO, Responsible Managers). | Document everything; do not let one person hold all the knowledge, keys, or relationships; succession planning for key roles. |
| **Tax / ATO risk** | Crypto tax rules are complex and changing; ATO data-matching and VASP reporting from 1 July 2027 will require systems Garland must build. | Accountant engaged early; exportable transaction histories for customers; systems built to produce ATO reporting. |

---

## 11. Next steps checklist

**Do these in order. Do not skip ahead to building.**

### Immediate (this week)

- [ ] Read this plan and the design plan in full, and understand §8 (regulatory roadmap) and §9 (financials).
- [ ] **Do not** take real money, offer real trading, or tell anyone Garland is a real exchange.
- [ ] Keep the Garland demo as a demo — it is a useful portfolio / sales template, and a useful wireframe for the real front end.
- [ ] Decide: pursue Garland as a serious, funded business — or keep the Garland demo as the freelance template for now? Both are valid. They are different projects, with different costs.
- [ ] Check the Garland name: ASIC company-name availability, IP Australia trademark, and domain availability.

### If Joel wants to pursue Garland as a real exchange

- [ ] **Get licensed Australian legal advice.** A lawyer enquiry draft has already been prepared. Ask for a written opinion on AUSTRAC VASP registration, AFSL / DAP, Australian Market Licence, and the authorised-representative route.
- [ ] Talk to an **accountant / tax adviser** about company structure, GST, and ATO reporting.
- [ ] Fill in the **[PLACEHOLDER]**s in this plan: funding identified, AMLCO / Responsible Manager / CTO names, CAC target, and revenue-per-customer target — with an accountant.
- [ ] Talk to **2–3 custodians** and **2–3 KYC vendors** for quotes and requirements.
- [ ] Talk to **banks** — start the conversation early, and be honest about what Garland is.
- [ ] Get quotes for **security audit, penetration testing, and insurance** — and find out whether insurers will cover a new exchange at all.
- [ ] Replace every assumption in §9 with real quotes and real numbers, with an accountant, before relying on the financials for any decision.
- [ ] **Do not** start building the real platform until the legal opinion is in, the funding is identified, and the AUSTRAC / AFSL path is confirmed in writing.

### If Joel wants to keep it as a demo / freelance template (recommended for now)

- [ ] Keep selling the Garland demo template — it is realistic, Aussie, AUD-first, and AU-allowed spot pairs only.
- [ ] Fix the remaining polish items (README badge, real screenshots) so it is fully ready to sell.
- [ ] Be clear in every listing that it is a **demo template, not a real exchange** — do not mislead buyers.
- [ ] Use the demo to win freelance work (e.g. building front ends for other businesses), rather than trying to operate a real exchange.

---

## 12. Sources

*All sources were consulted on 9 December 2026. The law and the market figures in this plan are changing — check the official AUSTRAC and ASIC pages for the current position, and get licensed legal advice before relying on any of this.*

### Market figures

- **Independent Reserve Cryptocurrency Index (IRCI) 2026** — 33% of Australians now own crypto, up from 31% in 2025 and 27.5% in 2024; 95% awareness; 53% of 25–34 year olds own crypto; 30% reported bank blocks/delays; 51% said the Digital Assets Framework Bill would increase confidence; 67% view Bitcoin as a legitimate financial asset.
  https://www.independentreserve.com/blog/knowledge-base/how-many-people-own-bitcoin-and-crypto-in-australia
  https://newshub.medianet.com.au/2026/03/aussie-crypto-ownership-hits-record-highs-despite-rising-bank-payment-blocks-survey-reveals/144410/
- **Independent Reserve Cryptocurrency Index (IRCI) 2025** — 31% of Australian adults own or have owned crypto (~6.2 million adults); Bitcoin held by 70% of crypto investors, Ethereum ~30%, Dogecoin 17.3%, XRP 15.1%, Solana 12.3%, Cardano 10.2%; 43.2% of men and 21.9% of women own crypto.
  https://www.independentreserve.com/blog/knowledge-base/how-many-people-own-bitcoin-and-crypto-in-australia
- **IBISWorld — Cryptocurrency Exchanges in Australia** — market size A$587.2 million in 2026, down 4.5% in 2026, up 23.8% in 2025, –15.2% CAGR 2021–2026.
  https://www.ibisworld.com/australia/market-size/cryptocurrency-exchanges/5539/
- **IMARC Group — Australia Cryptocurrency Exchange Market** — USD 1,237.0 million in 2025, projected USD 9,506.4 million by 2034, CAGR 24.67% (2026–2034). Analyst forecast — treat with scepticism.
  https://www.imarcgroup.com/australia-cryptocurrency-exchange-market
- **AUSTRAC registrations** — 427 digital currency exchange registrations as of April 2025; 417 active in early 2025 (AUSTRAC releases, via Claight analysis).
  http://hub.claight.com/statistics/cryptocurrency-exchanges-in-australia
- **ATO data (via CompareCrypto, 2026)** — SMSF crypto holdings approximately A$3.02 billion (ATO data published in 2025).
  https://comparecrypto.com.au/blog/one-third-australians-own-crypto-2026/

### Regulation — official sources (read these first)

- **AUSTRAC — Register as a remittance or virtual asset service provider**
  https://www.austrac.gov.au/new-austrac/register-us/register-us-remittance-or-virtual-asset-service-provider
- **AUSTRAC — Virtual asset service providers overview**
  https://www.austrac.gov.au/industry-and-business/your-industry/virtual-asset-service-providers/virtual-asset-service-providers-overview
- **AUSTRAC — Registration questions for virtual asset service providers**
  https://www.austrac.gov.au/new-austrac/register-us/registration-questions-virtual-asset-service-provider
- **ASIC — Digital assets: Financial products and services (Information Sheet 225)**
  https://www.asic.gov.au/regulatory-resources/digital-transformation/digital-assets-financial-products-and-services
- **ASIC — Deadline looms for digital asset businesses to apply for a licence**
  https://www.asic.gov.au/about-asic/news-centre/news-items/deadline-looms-for-digital-asset-businesses-to-apply-for-a-licence

### Companion documents (same folder)

- `REAL-EXCHANGE-DESIGN-PLAN.md` — full design plan: architecture, security, compliance, team, costs (A$800,000–$2,500,000+ first year, indicative), and 12–24 month timeline. This business plan is based on it and does not contradict it.
- `AUSTRAC-REGISTRATION-CHECKLIST.md` — AUSTRAC VASP registration checklist.
- `LAWYER-ENQUIRY-DRAFT.md` — draft enquiry to an Australian crypto lawyer (AFSL House).

---

*End of draft. This business plan is a planning document only. Get licensed Australian legal and accounting advice before acting on it, and replace every assumption and placeholder with real numbers before relying on it for any decision.*
