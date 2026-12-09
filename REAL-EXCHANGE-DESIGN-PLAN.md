# Garland Exchange — Design Plan for a REAL Crypto Exchange in Australia

**Status: PLANNING / DESIGN DOCUMENT ONLY**
**Date:** 9 December 2026
**Prepared for:** Joel (mrj101-dotcom)
**Project:** Garland Exchange — from demo template to a real Australian crypto exchange
**Note:** formerly Meridian Exchange (renamed 9 December 2026, after an ASIC check showed Garland Exchange appears available and Meridian Exchange is not available — THE MERIDIAN EXCHANGE registered 28/06/2026; ASIC check is indicative only, not a guarantee, and a trademark check is still separate). Previously Moelzy Exchange. The GitHub repo is still `mrj101-dotcom/Moelzy`.

> **This is not a working exchange. It is not legal advice, financial advice, or a licence application.**
>
> This document is a design and planning guide only. It contains **no code that handles real money, no real wallets, no real KYC, and no live trading**. Nothing in this plan authorises Joel — or anyone else — to take real customer funds, offer real trading, or hold themselves out as a licensed exchange.
>
> **Do not take any step toward real trading without licensed Australian legal advice, a registered company, AUSTRAC registration, and (where required) an AFSL. Getting this wrong can be a criminal offence, can attract very large civil penalties, and can leave Joel personally liable.**
>
> The current Garland Exchange on GitHub (`mrj101-dotcom/Moelzy`, live demo at `https://mrj101-dotcom.github.io/Moelzy/`) is a **demo-only template** — pretend money, simulated prices, no real trading. It must never be used for real money (see §7).

---

## Contents

1. [Vision and scope](#1-vision-and-scope)
2. [Australian licensing — the centrepiece](#2-australian-licensing--the-centrepiece)
3. [Architecture](#3-architecture)
4. [Security](#4-security)
5. [Compliance in Australia (beyond licensing)](#5-compliance-in-australia-beyond-licensing)
6. [User journey](#6-user-journey)
7. [What NOT to do — why the demo must not be used for real money](#7-what-not-to-do--why-the-demo-must-not-be-used-for-real-money)
8. [Team, costs and timeline](#8-team-costs-and-timeline)
9. [Next steps checklist for Joel](#9-next-steps-checklist-for-joel)
10. [Sources](#10-sources)

---

## 1. Vision and scope

### 1.1 What a real Garland Exchange would be

A real Garland Exchange would be an Australian, AUD-first spot crypto exchange for retail customers in Australia:

- **Spot trading only, to start.** Customers buy and sell crypto for Australian dollars (AUD), and swap one crypto for another.
- **AUD pairs first:** BTC/AUD, ETH/AUD, SOL/AUD, XRP/AUD, ADA/AUD, DOGE/AUD, USDT/AUD, USDC/AUD, plus other mainstream coins that are lawfully available to Australian retail customers.
- **No futures, no perpetuals, no leverage, no margin, no derivatives for retail customers.** These are not available to Australian retail customers on Binance Australia, and they add a whole extra layer of licensing, risk and consumer-protection obligations. They are out of scope for a first launch — and should only ever be reconsidered with specific legal advice.
- **No tokenised stocks, no tokenised securities.** The Tesla token (TSLAB) is not available to Australian Binance accounts, and tokenised securities are financial products with their own licensing issues. Out of scope.
- **No privacy coins.** Monero (XMR) is delisted / not traded on Binance and is high-risk for AML/CTF purposes. Do not list privacy coins at launch.
- **Australian customers only, to start.** No overseas marketing, no offshore customers, no attempt to dodge Australian law by incorporating overseas. Australian law applies where the service is provided in Australia, including from offshore — an offshore structure does not avoid it (ASIC INFO 225).

### 1.2 What it would NOT be (at launch)

- Not a bank. Customer AUD must be held in segregated trust / client-money accounts, not mixed with company money.
- Not a fund manager or adviser. No investment advice, no "best coin" recommendations, no guaranteed returns.
- Not a lender. No crypto lending / "earn" product that pays a fixed yield — ASIC has treated fixed-yield digital-asset products as financial products (see the Block Earner High Court decision, June 2026, discussed in the sources below). Any future staking / earn product needs its own legal analysis.
- Not a decentralised exchange. A centralised, custodial exchange is a regulated business. Calling it "DeFi" does not remove the obligations.

### 1.3 Success criteria for a real launch

A real launch is only a success if **all** of these are true at the same time:

1. AUSTRAC VASP registration is in force, with an AML/CTF program that actually works.
2. Any required AFSL (or authorised-representative arrangement) is in force — see §2.
3. Customer funds are segregated, reconciled daily, and mostly in cold storage.
4. Independent security audit and penetration testing have been completed, with material findings fixed.
5. Insurance is in place (see §4.7).
6. The platform has been tested with real users, real bank transfers and real (small) crypto withdrawals, end to end, before public launch.
7. Support, complaints and incident-response processes are staffed and tested.

If any one of those is missing, do not launch.

---

## 2. Australian licensing — the centrepiece

> **Read this section first. It is the whole reason a real exchange is a multi-month, multi-hundred-thousand-dollar project, not a website build.**
>
> **Joel must get licensed Australian legal advice before taking any step toward real trading.** The law in this area changed in 2026 and is still changing. Dates, thresholds and transitional relief in this document were correct as at the sources consulted on 9 December 2026, and **must be re-checked with a lawyer** before Joel relies on them.

Australia regulates crypto exchanges on **two separate tracks at once**. Being compliant on one track does not make you compliant on the other.

| Track | Regulator | What it covers | Key law / guidance |
|---|---|---|---|
| **1. AML/CTF — financial crime** | AUSTRAC | Who you are, who your customers are, how you detect and report money laundering / terrorism financing | *Anti-Money Laundering and Counter-Terrorism Financing Act 2006* (AML/CTF Act), as amended; AML/CTF Rules 2025 |
| **2. Financial services licensing** | ASIC | Whether what you offer is a "financial service" / "financial product", and whether you need an Australian Financial Services Licence (AFSL) | *Corporations Act 2001*; ASIC Information Sheet 225 (INFO 225); *Corporations Amendment (Digital Assets Framework) Act 2026* |

There is also a third set of obligations that sit alongside both tracks: privacy (Privacy Act 1988, OAIC), tax (ATO), consumer law (Australian Consumer Law), and banking / payments (see §5).

### 2.1 Track 1 — AUSTRAC: VASP registration (mandatory, before you start)

#### 2.1.1 What it is

AUSTRAC is Australia's financial-intelligence and AML/CTF regulator. Any business that provides a **"registrable virtual asset service"** with a geographical link to Australia **must be registered with AUSTRAC as a Virtual Asset Service Provider (VASP) before it provides the service**. It is illegal to provide virtual asset services in Australia without being registered.

AUSTRAC's own words, on its VASP overview page:

> "You must be registered with us before you can provide virtual asset services in Australia. It's illegal to provide virtual asset services in Australia without being registered."

The old term "Digital Currency Exchange (DCE) provider" has been renamed to the internationally recognised term **Virtual Asset Service Provider (VASP)**. Existing DCEs became VASPs automatically under the reforms — but a **new** business like Garland must enrol and register from scratch.

#### 2.1.2 Which services trigger registration?

Under the expanded regime in force from **31 March 2026**, registration is required for:

- **Fiat-to-crypto exchange** — exchanging AUD (or other fiat) for crypto, or crypto for fiat. This was already regulated before 31 March 2026.
- **Crypto-to-crypto exchange** — exchanging one crypto for another (e.g. BTC for ETH). Newly regulated from 31 March 2026.
- **Custody / safekeeping** — holding or managing crypto on behalf of customers. Newly regulated from 31 March 2026. This matters enormously for Garland: a custodial exchange **holds customer crypto**, so it is a custody service as well as an exchange service.
- **Transfer services** — sending or receiving virtual-asset transfers for customers.
- **Services connected with a token offer** the business participates in.
- **Stablecoin issuance or redemption** with an Australian nexus, OTC desks, and crypto ATM operations (not in Garland's scope, but relevant if scope ever expands).

**Bottom line for Garland:** a spot exchange that takes AUD, holds customer crypto in wallets, and lets customers withdraw it is providing **at least three** registrable services (fiat-to-crypto, crypto-to-crypto, and custody). It must be registered for all of them.

#### 2.1.3 Registration is not a licence — and it is not a formality

AUSTRAC registration is **not** the same as an AFSL, and it is **not** a rubber stamp:

- Registration confirms AUSTRAC has assessed the business's ML/TF risk and is satisfied it can manage it. AUSTRAC can **refuse, suspend, cancel, or impose conditions** on a registration.
- AUSTRAC maintains a **publicly searchable VASP Register**. Banks, payment processors and counterparties now routinely check it before onboarding a crypto business. Not being on it is a practical barrier to getting a bank account.
- Operating unregistered is a **strict-liability criminal offence** — up to 2 years' imprisonment or 500 penalty units, rising to 7 years or 2,000 penalty units for repeat breaches, plus civil penalties (per the compliance guidance consulted).
- Registration lasts **3 years** and must be renewed. Changes to the business must be notified to AUSTRAC **within 14 days**.

#### 2.1.4 The application process — what AUSTRAC actually asks for

From AUSTRAC's official registration guidance:

1. **Enrol with AUSTRAC** through AUSTRAC Online. Enrolment is the first step; registration is a separate application after enrolment.
2. **Apply for registration** through AUSTRAC Online. The form can be saved and returned to within 14 days.
3. **AUSTRAC may take up to 90 days** to assess the application, and may ask for more information during that time. Third-party guides report real timelines of **6 weeks to 6 months** from a complete submission. Do not plan a launch date that depends on a fast approval.
4. **Transitional rule (important, time-limited):** providers of the *newly* regulated virtual asset services who applied for registration **before 29 July 2026** could continue providing those services while AUSTRAC decided. That window has now passed for a new applicant — Joel cannot rely on it. A new business must wait for approval before providing the service.

**Information AUSTRAC requires in the application** (from AUSTRAC's registration questions):

- The registrable designated services the business will provide
- All beneficial owners of the business, and key personnel involved in running it
- Serious offences of the business or key personnel
- An understanding of the ML/TF risks the business presents and how it will mitigate them
- Details of the AML/CTF program and policies (see §2.1.5)
- Delivery channels (website, app, API, OTC, etc.)
- What kinds of virtual assets the business will deal with (cryptocurrencies, stablecoins, privacy coins, tokenised assets, wrapped assets, NFTs, DeFi tokens, governance tokens — AUSTRAC asks about **each** category)
- **Every virtual-asset wallet controlled by the business** — for each wallet, details must be provided
- How the business will accept deposits of money or virtual assets, and how customers will withdraw them
- Whether transaction or time limits will apply
- Expected transaction numbers and total value per month over the first 12 months
- Foreign registrations, affiliate registrations (if any)
- Whether any key personnel have previously applied for, or been a beneficial owner of a business that applied for, registration as a remitter or VASP

**Eligibility / fit-and-proper:** AUSTRAC considers whether registration could pose a significant ML/TF or other serious-crime risk. It looks at the business and its key personnel, including criminal history. National Police Certificates are required for directors, the AML/CTF compliance officer, and ultimate beneficial owners controlling at least 25% of the business (per third-party guides). A nominee director with no real governance role does not satisfy the requirement for an Australian-based director.

**Company structure:** the business must be an Australian Pty Ltd (or a registered foreign company branch) with at least one Australian-based director with real governance responsibilities, and an Australian office address (a serviced / virtual office with real physical access may be acceptable — confirm with a lawyer).

#### 2.1.5 The AML/CTF program — the core document

AUSTRAC does not provide a template. The business must build its own AML/CTF program — or hire a specialist to build it — and AUSTRAC will assess whether it is genuine, operational, and tailored to the business.

Since the 2024 Amendment Act reforms (in force 31 March 2026 for existing reporting entities, and applying to new VASPs from the start):

- **One program, not two parts.** The old split into Part A and Part B of an AML/CTF program is gone. The program is now: (a) an **ML/TF risk assessment**, plus (b) **AML/CTF policies** — approved by a senior manager and overseen by the governing body (board).
- **Risk-based, outcomes-focused.** The program must identify and assess the ML/TF and proliferation-financing risks the business may reasonably face, and put in place **proportionate** measures to mitigate them. A copy-paste program from another business will not pass.
- **AML/CTF Compliance Officer (AMLCO).** A fit-and-proper individual at management level, with enough authority, independence and resources, must be designated. If services are provided through an Australian permanent establishment, the officer must be an **Australian resident**. AUSTRAC must be notified within 14 days of the designation.
- **Governing-body oversight.** The board / governing body must oversee the risk assessment and compliance with the policies. A senior manager must approve the risk assessment, the policies, and every update.
- **Independent evaluation.** The program must be independently evaluated at least **every 3 years**, testing the whole program including whether the business actually follows its own policies.

The program must cover, at a minimum:

- ML/TF risk assessment (customers, products, delivery channels, jurisdictions, transaction types)
- Customer due diligence (CDD) / KYC — see §5.1
- Ongoing customer due diligence and transaction monitoring
- Enhanced due diligence for high-risk customers
- Sanctions screening and politically exposed persons (PEP) screening
- Suspicious matter reporting (SMR), threshold transaction reporting (TTR), and international funds transfer instructions (IFTI)
- The Travel Rule for virtual-asset transfers (see §5.2)
- Record keeping (7 years)
- Employee due diligence, training, and a culture of compliance
- Outsourcing arrangements (if any KYC / monitoring is outsourced, the business remains responsible)
- Independent evaluation and regular review (at least annually, and whenever the business or its risks change)

**What AUSTRAC looks for in practice:** that the program is *real* — that staff are trained, that monitoring actually happens, that reports are actually filed, and that the business can show AUSTRAC evidence of all of it. AUSTRAC has publicly cleaned up the VASP register, removing businesses that appeared to no longer be trading, and treats the virtual-asset sector as a high money-laundering risk and a regulatory priority.

#### 2.1.6 Ongoing AUSTRAC obligations (after registration)

Registration is the start, not the end. A registered VASP must, on an ongoing basis:

- Verify every customer's identity **before** they transact (KYC / CDD)
- Monitor all transactions for unusual patterns
- File **Suspicious Matter Reports (SMR)** with AUSTRAC when it suspects money laundering, terrorism financing or other serious crime — and **not tip off** the customer
- File **Threshold Transaction Reports (TTR)** for cash transactions of **AUD $10,000 or more**, and for high-value virtual-asset transactions above the prescribed threshold
- File **International Funds Transfer Instructions (IFTI)** reports for value sent into or out of Australia
- Comply with the **Travel Rule** (see §5.2)
- Keep records for **7 years**
- Submit an **annual compliance report** to AUSTRAC
- Renew registration every **3 years**
- Notify AUSTRAC within **14 days** of changes to key personnel, beneficial owners, services, or other registration details
- Keep the AML/CTF program current, train staff, and have it independently evaluated at least every 3 years

Failure to report a suspicious matter, or sloppy KYC, can lead to suspension or cancellation of registration, civil penalties, and criminal liability.

### 2.2 Track 2 — ASIC: AFSL and the Digital Assets Framework (the part that changed in 2026)

#### 2.2.1 Why AFSL matters even for a "simple" spot exchange

Under the *Corporations Act 2001*, a person carrying on a business of providing **financial services** in Australia must hold an **Australian Financial Services Licence (AFSL)** with appropriate authorisations — unless an exemption applies.

Whether a crypto exchange needs an AFSL depends on **what it offers**, not on what it calls itself:

- If the exchange deals in, or holds, digital assets that are **financial products**, it needs an AFSL.
- ASIC's Information Sheet 225 (INFO 225), *Digital assets: Financial products and services*, explains how existing financial services law applies to digital assets. It was updated in December 2025 (following Consultation Paper 381). It says many digital-asset offerings — including **certain stablecoins, wrapped tokens, tokenised securities, staking arrangements, and digital-asset wallets** — can carry rights that make them financial products.
- ASIC has said that offshore or decentralised structures do not avoid Australian law: Australian laws apply where the digital asset is promoted or sold, or services are provided in relation to it, **in Australia, including from offshore**.

**This is the single most important legal question for Garland, and it cannot be answered in this document.** Whether Garland's planned spot trading, custody, and any future staking/earn product are financial services — and therefore need an AFSL — depends on the exact products, the exact terms, and the exact tokens listed. **Joel must get a written legal opinion on this from an Australian financial-services lawyer before building anything real.**

#### 2.2.2 The no-action period has ended — the 30 June 2026 deadline

ASIC gave the industry a transitional **class no-action position** while it updated INFO 225. Under it, ASIC did not intend to take enforcement action for unlicensed conduct involving digital-asset financial products, **provided** the business lodged a complete AFSL application (or variation) **by 30 June 2026** (or, for market / CS facility licences, notified ASIC in writing of its intention to apply and held a pre-meeting by that date).

ASIC's own notice is blunt:

> "Providers of financial services involving digital asset financial products should act quickly to decide whether they require an Australian Financial Services (AFS) licence (or variation to their existing AFS licence) and apply by 30 June 2026, before ASIC's no-action position expires."
>
> "Firms who need a licence or a variation to their existing authorisations, but do not apply by 30 June 2026, risk being in breach of financial services laws. Unlicensed conduct carries serious civil and criminal penalties under law, including significant fines that could reach up to 10% of annual turnover."

**As at December 2026, that deadline has passed.** A new business cannot rely on the no-action position. If Garland needs an AFSL, it must have it (or be an authorised representative of an existing AFSL holder — see §2.2.4) **before** it provides the service. There is no "apply later and trade now" option for a new entrant.

Note: some secondary sources give slightly different dates for the end of the no-action period (30 June 2026 vs 30 September 2026). The ASIC notice and the ASIC class no-action letter both use **30 June 2026** for the AFSL application lodgement deadline. Joel's lawyer must confirm the current position — do not rely on the later date.

#### 2.2.3 The Digital Assets Framework Act 2026 — the new regime (commences 9 April 2027)

On top of the existing AFSL regime, Parliament has passed a new framework:

- **Act:** *Corporations Amendment (Digital Assets Framework) Act 2026* — Royal Assent 8 April 2026, **commences 9 April 2027**, with a 6-month transition period (to 9 October 2027) to apply for an AFS licence or variation.
- **Two new categories of financial product:**
  - **Digital Asset Platform (DAP)** — a facility under which an operator holds digital tokens, either for itself or on behalf of others. A spot exchange that holds customer crypto **is a DAP**.
  - **Tokenised Custody Platform (TCP)** — a facility where an operator identifies and holds assets other than money, issuing a single digital token for each asset, giving the holder a right to redeem or direct delivery of that asset.
- **Consequence:** operators of DAPs and TCPs must hold an AFSL, comply with general AFSL obligations (including financial requirements), and comply with new asset-holding standards, transactional and settlement standards, Platform Rules (a contract between operator and client, or between clients), and tailored disclosure obligations (a DAP/TCP Guide, replacing a Product Disclosure Statement in this context).
- **De minimis exemption:** there is a narrow exemption where **both** of these are true — no single customer holds more than **A$5,000** with the platform, **and** the platform's annual transaction volume stays below **A$10 million**. Cross either threshold and an AFSL becomes mandatory. This is not a business model — it is a very small-scale exemption, and Joel must not design a business around staying under it without legal advice (the thresholds, and how they are measured, are set by the Act and regulations, and ASIC has new powers to designate platforms and prohibit products/conduct).
- **ASIC consultation:** ASIC released Consultation Paper 392 (CP 392) in October 2026 on implementation — draft regulatory guide, draft instruments, and draft asset-holding / transactional standards. The proposals are preliminary and may change after consultation. Joel's lawyer should check the final versions before Garland relies on them.
- **The Act does not deem all digital assets to be financial products.** Existing financial-services law (INFO 225) continues to apply. The DAP/TCP regime adds a licensing requirement for *platform operators* on top of it.

**Practical consequence for Garland:** even if a lawyer concludes that plain BTC/AUD spot trading is not currently a financial service, the DAP regime from April 2027 is likely to require an AFSL for operating a platform that holds customer tokens. Any realistic launch timeline for a real exchange runs into the DAF Act. **Plan for an AFSL from the start; do not plan to launch without one and "sort it out later".**

#### 2.2.4 AFSL options — what "getting an AFSL" actually means

There are three realistic routes, in order of increasing control (and cost):

| Route | What it means | Rough reality |
|---|---|---|
| **A. Become an authorised representative of an existing AFSL holder** | Garland operates under someone else's licence, within the scope that licensee authorises, and under their supervision. | Fastest and cheapest way to operate lawfully, *if* a suitable licensee will take Garland on. The licensee controls the scope, takes a fee / revenue share, and can withdraw authorisation. Garland does not hold its own licence. |
| **B. Apply for its own AFSL** | Garland applies to ASIC for an AFSL with the relevant authorisations (e.g. deal in financial products, provide custody / operate a DAP). | The proper long-term route. ASIC assesses the business, its responsible managers, its financial resources, its compliance arrangements, and its systems. Applications are detailed, slow (months), and expensive — and ASIC can refuse or impose conditions. |
| **C. Buy / acquire an existing AFSL holder** | Acquire a company that already holds a suitable AFSL. | Sometimes faster than a fresh application, but requires due diligence, ASIC notification / approval of changes, and the licence's existing conditions may not cover Garland's activities. Not a shortcut around ASIC scrutiny. |

**AFSL obligations once licensed** (general obligations under s912A of the Corporations Act, plus DAP-specific obligations from April 2027):

- Do all things necessary to ensure financial services are provided **efficiently, honestly and fairly**
- Have adequate **financial resources** (ASIC Regulatory Guide 166 — financial requirements; the exact requirement depends on the authorisations)
- Have adequate **risk management, technological resources, and human resources**
- Maintain a **compliance program** and a **dispute-resolution system** (internal dispute resolution, plus membership of the Australian Financial Complaints Authority — AFCA)
- Have **responsible managers** who are fit and proper and have the relevant knowledge and experience
- Have **compensation arrangements** (professional indemnity insurance, or an alternative approved by ASIC)
- Comply with **disclosure** obligations (DAP/TCP Guide, Platform Rules)
- Comply with **asset-holding standards** — how client assets are held, segregated, and reconciled
- Keep records, lodge reports with ASIC, and submit to ASIC surveillance

**Market licence note:** if Garland operates a facility where multiple buyers and sellers meet and trade with each other (a true order-book market), ASIC may also consider whether an **Australian Market Licence** is required. A simple "buy from Garland / sell to Garland" broker model is different from a multi-party market. The exact model matters — another question for the lawyer. The no-action letter also covered market-licence notifications by 30 June 2026.

#### 2.2.5 Required vs optional — a summary table for a spot exchange

| Registration / licence | Required for a real AU spot exchange? | Notes |
|---|---|---|
| **AUSTRAC VASP registration** | **Yes — mandatory, before starting** | Fiat-to-crypto, crypto-to-crypto, custody, transfers. 3-year renewal. |
| **AFSL (own licence, or authorised-representative arrangement)** | **Very likely yes — get a written legal opinion** | Depends on products offered; DAP regime from 9 April 2027 makes it likely mandatory for a platform holding customer tokens. De minimis exemption is very narrow (A$5,000 per customer / A$10m annual volume). |
| **Australian Market Licence** | **Possibly — legal advice needed** | Depends on whether the platform is a multi-party market or a broker. |
| **AFCA membership** | **Yes, if AFSL-licensed** | Required dispute-resolution scheme for financial services. |
| **Company registration (ASIC)** | **Yes** | Australian Pty Ltd, Australian director, Australian address. |
| **Bank account / payments** | **Practically required** | Banks will ask for AUSTRAC registration and the AML/CTF program before opening an account. This is often the hardest practical step. |
| **Privacy / data** | **Yes** | Privacy Act obligations; see §5.5. |
| **Tax registrations** | **Yes** | ABN, GST considerations, PAYG if employing staff. |

**Nothing in this table is optional if it applies.** "Optional" in this context means only "may not apply to Garland's exact model" — and that is a question for a lawyer, not a business decision Joel can make himself.

### 2.3 What AUSTRAC and ASIC will actually look for

Both regulators care less about a polished website and more about whether the business is **real, resourced, and honest**:

- **Real people, real governance.** Named directors and responsible managers with relevant experience, police checks, and a board that actually oversees compliance.
- **Real money behind it.** Enough capital to operate, to meet financial-resource requirements, to pay for audits and insurance, and to survive a downturn without dipping into customer funds.
- **Real systems.** KYC that works, transaction monitoring that actually flags things, reports that are actually filed, records that are actually kept.
- **Real segregation.** Customer AUD and crypto kept separate from company money, reconciled daily, and auditable.
- **Honest marketing.** No promises of returns, no "guaranteed" anything, no misleading claims about licensing ("AUSTRAC registered" is not the same as "ASIC licensed" or "government approved" — and must not be presented as if it were).

### 2.4 The single biggest licensing risk

**Timing.** The DAF Act commences 9 April 2027. AUSTRAC registration can take 6 weeks to 6 months. An AFSL application can take many months. A security audit, insurance, and banking can each take months. If Joel starts now (December 2026), a realistic, lawful launch is a **2027** project — and the regulatory landscape will have changed by then. Any plan that assumes a launch in weeks is not a real plan.

---

## 3. Architecture

*This section describes what a real exchange would need to be built from. It is a design, not a build. The demo template (single HTML files, localStorage, CoinGecko public API, simulated order book) is not an architecture for a real exchange — see §7.*

### 3.1 High-level system map

```
Customers (web app / mobile app)
        │
        ▼
  CDN + WAF + DDoS protection (e.g. Cloudflare)
        │
        ▼
  Web / API layer (authenticated, rate-limited)
        │
        ├─► Trading API (orders, order book, market data)
        ├─► Accounts API (KYC, profile, settings)
        ├─► Payments API (AUD deposits / withdrawals)
        └─► Admin / compliance console (staff only, separate access)
        │
        ▼
  Core services (internal, private network only)
        ├─► Matching engine (in-memory, deterministic, audited)
        ├─► Ledger (double-entry, every cent / satoshi accounted for)
        ├─► Wallet service (hot / warm / cold, signing)
        ├─► Market-data service (price feeds, charts)
        ├─► KYC / AML service (identity, screening, monitoring)
        └─► Notifications (email, SMS, push)
        │
        ▼
  Data layer
        ├─► Primary database (PostgreSQL, replicated, encrypted)
        ├─► Audit / event log (append-only, tamper-evident)
        ├─► Object storage (KYC documents, encrypted)
        └─► Cache / queue (Redis, message queue)
        │
        ▼
  External
        ├─► Bank / payments provider (AUD rails — PayID, BPAY, bank transfer)
        ├─► KYC vendor (identity verification, document checks)
        ├─► Sanctions / PEP screening vendor
        ├─► Blockchain nodes / APIs (per chain, with redundancy)
        ├─► Third-party custodian (if used — see §3.4)
        └─► AUSTRAC reporting (via AUSTRAC Online / reporting systems)
```

### 3.2 Frontend

- **Web app** (the Garland demo is a useful *visual* reference for layout, not a codebase to reuse for real money).
- **Mobile app** (iOS / Android) — a real exchange needs one; most retail customers trade on mobile.
- **Public API** for advanced customers — with API keys, IP whitelisting, and rate limits. API access must be gated behind the same KYC and security as the web app.
- **Accessibility, responsiveness, and Australian English** throughout. All prices in AUD, with clear fees.

### 3.3 Backend and matching engine

- **Matching engine:** the heart of the exchange. It must be deterministic (same input → same output, every time), fast (sub-millisecond order matching), and fully audited. It should be a separate, isolated service — not part of the web server. Price-time priority is the standard rule (best price first, then earliest order).
- **Ledger:** a double-entry ledger is non-negotiable. Every AUD deposit, every trade, every fee, every withdrawal must be recorded as balanced entries. The ledger is the source of truth for customer balances — not the wallet balances, and not the database's "balance" column.
- **Order book:** real orders from real customers, stored in the matching engine. The demo's simulated order book (random bids/asks generated in the browser) must be replaced entirely.
- **Market data:** real price feeds. CoinGecko's public API is fine for a demo, but a real exchange needs a proper market-data feed (multiple sources, with fallbacks), and its own trade prices come from its own order book.
- **Databases:** PostgreSQL (or equivalent) with replication, point-in-time recovery, and encryption at rest. Separate databases (or at least separate schemas) for trading, accounts, and compliance, so a breach of one does not expose all.
- **Infrastructure:** cloud (AWS / Azure / GCP) in Australian regions (Sydney), with multi-availability-zone redundancy, infrastructure-as-code, and no single point of failure. All internal traffic encrypted (TLS 1.3). All secrets in a secrets manager / HSM, never in code or environment files that are committed to GitHub.

### 3.4 Wallets and custody — the most important decision

This is the decision that determines most of the risk, cost, and licensing.

| Option | What it means | Pros | Cons |
|---|---|---|---|
| **A. Self-custody (Garland holds the keys)** | Garland generates and controls all customer wallets, with hot / warm / cold tiers (see below). | Full control; no third-party fees; direct control of security. | Full responsibility. A key compromise can lose all customer funds. Needs HSMs, multi-sig / MPC, cold-storage procedures, and deep expertise. Highest insurance cost. |
| **B. Third-party custodian** | A licensed, audited custodian (e.g. an institutional custodian) holds the crypto; Garland's platform talks to it via API. | Custodian brings audited security, insurance, and expertise. Lower direct key-management risk. | Custodian fees; dependence on a third party; Garland must still do due diligence on the custodian, and remains responsible to its customers. The custodian's failure is still Garland's problem with customers. |
| **C. Hybrid** | Third-party custodian for the bulk (cold), Garland hot wallets for day-to-day withdrawals, with strict limits. | Balances control and risk. Common in practice. | Most complex to operate; two systems to secure and reconcile. |

**Recommendation for the design:** plan for **Option C (hybrid)**, with a third-party custodian as the primary cold-storage provider, and Garland-operated hot wallets only for small, capped amounts. Get quotes from custodians early — their requirements will shape the architecture.

**Hot / warm / cold tiers (industry standard):**

- **Cold storage (95%+ of assets):** private keys kept offline, air-gapped, in HSMs, geographically distributed, multi-signature (e.g. 3-of-5) or MPC threshold signing. No internet access. Withdrawals from cold require multiple authorised people, with time delays (24–48 hours for large withdrawals).
- **Warm storage (small %):** keys in HSMs, online but with strict controls, used to top up hot wallets.
- **Hot wallets (minimal, capped):** online, for same-day withdrawals only. Balances capped at a small percentage of total holdings and a fixed AUD amount. If a hot wallet is compromised, the loss is bounded.
- **Segregation:** customer crypto must be segregated from company crypto. Each customer's holdings must be traceable in the ledger to specific wallets / UTXOs / addresses.
- **Proof of reserves:** publish cryptographic proof of reserves (e.g. Merkle-tree attestations) with independent auditor attestation, so customers can verify their funds are held. This is now an expected transparency measure, not a nice-to-have.

### 3.5 APIs and integrations

- **Banking / AUD rails:** PayID (near-instant AUD deposits), bank transfer (BSB / account number), and possibly BPAY. Each needs a banking partner — and banks will do their own due diligence on Garland (see §2.3). **Do not assume a bank account is easy to get.** Many Australian crypto businesses have had accounts closed or refused. Start banking conversations early, in parallel with licensing.
- **KYC vendor:** electronic identity verification (document + biometric / liveness check), sanctions and PEP screening, and ongoing monitoring. The vendor must be able to verify Australian documents (driver licence, passport, Medicare) and handle the Privacy Act implications of biometric data.
- **Blockchain:** run your own nodes (or use a reputable node provider with redundancy) for each supported chain. Do not rely on a single public API for customer funds.
- **AUSTRAC reporting:** systems to generate SMR, TTR and IFTI reports in AUSTRAC's required formats, and to file them on time.
- **Tax reporting:** systems to generate customer tax summaries (CGT events, staking income) and, from 1 July 2027, to report Australian users' transactions to the ATO under draft legislation (see §5.6).

### 3.6 What the demo already gets right (as a design reference)

- Binance-style layout, AUD-first, AU-allowed spot pairs only.
- Live market feel, order book, candlestick chart, buy/sell panel.
- Wallet detail pages, Markets, Earn, and a Futures page that honestly says futures are disabled in Australia.

None of that is reusable as real-exchange code — but it is a useful **wireframe** for what the real frontend should look like.

---

## 4. Security

*Security is not a feature to add at the end. For a custodian of other people's money, it is the product.*

### 4.1 Authentication and account security

- **Passwords:** strong password policy, bcrypt / Argon2 hashing, never stored in plain text, never logged.
- **Two-factor authentication (2FA):** mandatory for all customers — authenticator app (TOTP) as a minimum; support hardware security keys (WebAuthn / FIDO2) as the strongest option. SMS 2FA alone is not sufficient (SIM-swap risk).
- **Withdrawal whitelisting:** customers can whitelist withdrawal addresses; withdrawals to a new address require a delay (e.g. 24–48 hours) and email + 2FA confirmation.
- **Withdrawal limits and delays:** daily limits, velocity limits, and manual review for large withdrawals. Large withdrawals trigger additional approval.
- **Session management:** short session lifetimes, device fingerprinting, IP / location anomaly detection, and the ability for customers to see and revoke active sessions.
- **Account recovery:** a secure, manual recovery process — never via a single email link, and never by support staff resetting 2FA without strong identity verification.
- **Anti-phishing:** allow customers to set an anti-phishing code that appears in all genuine Garland emails.

### 4.2 Infrastructure security

- **Encryption:** AES-256 at rest, TLS 1.3 in transit, everywhere. No unencrypted internal traffic.
- **Secrets:** HSM-backed key management; secrets in a secrets manager, rotated regularly; no secrets in code, in GitHub, or in chat.
- **Network:** private networks for core services, WAF, DDoS protection, intrusion detection, and strict firewall rules (least privilege — every service can only talk to the services it needs).
- **Access control:** role-based access, least privilege, multi-factor authentication for all staff, and no shared accounts. All staff access logged.
- **Patching:** a defined patching cadence, with emergency patching for critical vulnerabilities.
- **Backups:** encrypted, tested backups, stored separately from production, with a tested restore procedure.

### 4.3 Custody security (see also §3.4)

- Multi-signature / MPC threshold signing for all production keys (e.g. 3-of-5).
- Hardware security modules (HSMs) for key generation and signing.
- Geographic distribution of keys and key holders.
- Quarterly access reviews, annual rotation of key holders (with identity checks).
- Quarterly recovery drills — simulate losing a device / key holder and prove access can be restored with n-1 signatures.
- No single employee can move funds alone. No single system can move funds without human approval above a threshold.

### 4.4 Audits and testing

| Audit / test | Frequency | Notes |
|---|---|---|
| Independent security audit (code + infrastructure) | Before launch, then at least annually | Reputable firm, public summary of findings and remediation |
| Penetration testing | Before launch, then at least quarterly | Certified ethical hackers, including social engineering |
| Smart-contract audit | Before launch of any smart-contract feature | Not needed for a pure centralised spot exchange, but needed if Garland ever deploys contracts |
| SOC 2 Type II | Aim for within 12–18 months of launch | Assesses whether security / availability / confidentiality controls operated effectively over 6–12 months |
| ISO 27001 | Aim for within 18–24 months | Information-security management system certification |
| Bug bounty program | After launch, once the platform is stable | Incentivise security researchers to report vulnerabilities responsibly, with clear scope and rewards |
| Red-team exercises | At least annually | Simulate a real attacker, including insider-threat scenarios |

### 4.5 Monitoring and incident response

- **24/7 security monitoring** (SIEM), with alerts for suspicious logins, unusual withdrawals, large transfers, and system anomalies.
- **Automated freeze:** the ability to rapidly freeze withdrawals, freeze a customer account, or halt trading, tied to a governance / security escalation path.
- **Incident-response plan:** a written plan, tested regularly, covering: detection and assessment (0–1 hour), containment and asset freezing (1–4 hours), investigation and root-cause analysis, notification (customers, AUSTRAC, ASIC, OAIC for privacy breaches, police where appropriate), and remediation.
- **On-chain analytics:** relationships with on-chain analytics firms to trace and, where possible, recover funds after an incident.
- **Communication plan:** pre-drafted customer communications for outages, security incidents, and regulatory notices — honest, prompt, and specific.

### 4.6 Transparency and trust

- Proof of reserves (Merkle-tree, auditor-attested) — see §3.4.
- Public status page for uptime and incidents.
- Public security page: what controls are in place, what audits have been done, and what insurance covers (without revealing details that would help an attacker).
- Clear terms of service, fee schedule, and risk warnings — in plain Australian English, not legal jargon that hides the risks.

### 4.7 Insurance

- **Crime insurance:** covers losses from theft, including external hacking and internal employee theft. This is the most relevant coverage for a custodian.
- **Specie insurance:** covers physical assets, including cold-storage devices and cryptographic material.
- **Professional indemnity / cyber insurance:** covers other losses, including data breaches and system failures.
- **Limits matter more than headlines.** A custodian advertising "$500 million in coverage" may have per-incident limits, deductibles, and exclusions that mean far less is actually payable. Joel's broker and lawyer must review the actual policy wording.
- Insurance is **not a substitute for security**. Insurers will require evidence of controls before they will insure a new exchange — and may refuse, or charge very high premiums, if controls are weak.

---

## 5. Compliance in Australia (beyond licensing)

### 5.1 KYC / customer due diligence (CDD)

- **Before a customer can trade,** Garland must establish a set of matters about the customer on reasonable grounds (the outcomes-based CDD approach under the reformed AML/CTF Act), including:
  - Full name, date of birth, residential address
  - Government-issued ID (verified electronically where possible; manual review where needed)
  - For companies / trusts: beneficial owners (anyone controlling ≥25%), directors, and trustees
  - Source of funds / source of wealth, for higher-risk customers
  - Sanctions screening and PEP screening
- **Ongoing CDD:** monitor the customer and their transactions over time; update CDD when circumstances change; apply enhanced due diligence to high-risk customers.
- **Risk-based tiers:** a low-risk Australian retail customer with small deposits may need less intrusive checks than a high-risk customer, a large depositor, or a customer from a high-risk jurisdiction. The tiers must be documented in the AML/CTF program and applied consistently.
- **No anonymous accounts.** No trading before KYC is complete. No exceptions.
- **Biometrics and privacy:** if KYC uses selfie / liveness / biometric checks, the Privacy Act (including rules on biometric data) and the OAIC's guidance apply. The KYC vendor's handling of biometric data must be assessed.

### 5.2 The Travel Rule

From **1 July 2026**, Australian VASPs must comply with the **Travel Rule** for virtual-asset transfers: when processing a transfer, the VASP must collect and transmit sender (originator) and recipient (beneficiary) information, in line with FATF standards.

- The rule applies to transfers above a prescribed threshold (the exact AUD threshold was still being finalised through AUSTRAC rule-making at the time of the sources consulted — Joel's lawyer must confirm the current threshold).
- Transfers to **unhosted / personal wallets** need extra checks. From **31 March 2029**, unverified personal-wallet transfers must be reported (per the compliance guidance consulted).
- Garland's system must be built to collect, transmit, and store Travel Rule information from day one — it cannot be bolted on later.

### 5.3 Transaction monitoring and reporting

- **Real-time monitoring** for: structuring (splitting transactions to avoid thresholds), rapid movement of funds, transactions with high-risk jurisdictions, unusual patterns for a customer's profile, and sanctions hits.
- **SMR (Suspicious Matter Report):** file with AUSTRAC when Garland suspects a transaction may be linked to money laundering, terrorism financing, or other serious crime. Do not tip off the customer.
- **TTR (Threshold Transaction Report):** file for cash transactions of AUD $10,000 or more, and for high-value virtual-asset transactions above the prescribed threshold.
- **IFTI (International Funds Transfer Instruction):** file for instructions to transfer value into or out of Australia.
- **Annual compliance report** to AUSTRAC.

### 5.4 Record keeping

- Keep **all** transaction records, customer records, CDD records, and reports to AUSTRAC for **7 years**.
- Records must be retrievable, complete, and tamper-evident. If AUSTRAC asks for a customer's file, Garland must be able to produce it quickly.

### 5.5 Privacy, consumer law, and other obligations

- **Privacy Act 1988 (Cth):** Garland will hold sensitive personal information (ID documents, biometrics, financial data). It must have a privacy policy, a data-breach response plan, and (if it meets the threshold) comply with the Notifiable Data Breaches scheme. The OAIC is the regulator.
- **Australian Consumer Law:** no misleading or deceptive conduct, no unfair contract terms, and clear disclosure of fees, risks, and terms. "AUSTRAC registered" must not be presented as "government approved" or "ASIC licensed".
- **Financial services disclosure:** if AFSL-licensed, the DAP/TCP Guide and Platform Rules (from April 2027) replace a standard PDS in this context — the exact disclosure documents must be drafted by a lawyer.
- **Complaints and disputes:** internal dispute resolution (IDR) plus AFCA membership (if AFSL-licensed). Complaints must be handled promptly and fairly, with clear timeframes.
- **Marketing:** no promises of returns, no "guaranteed" profits, no targeting of vulnerable people, and clear risk warnings on all marketing. Social-media marketing must comply with the same rules as any other advertising.

### 5.6 Tax

- **For customers:** the ATO treats crypto as a **CGT asset**, not currency. Every disposal — selling for AUD, swapping one crypto for another, spending crypto, gifting it — is a CGT event. Staking rewards are ordinary income when received. Garland must provide customers with clear, exportable transaction histories (CSV) so they can do their tax, and must not give tax advice.
- **For Garland (the business):** company tax, GST considerations (the GST treatment of crypto supplies is complex — get tax advice), PAYG if employing staff, and fringe-benefits tax if relevant.
- **ATO data matching and reporting:** the ATO already collects data from exchanges through its data-matching program. Draft legislation would require registered VASPs to **report Australian users' transactions to the ATO from 1 July 2027**. Garland's systems must be able to produce that reporting.

---

## 6. User journey

A real customer journey, end to end, with the compliance and security controls built in — not bolted on.

### 6.1 Signup and KYC

1. Customer creates an account with email + strong password + 2FA setup.
2. Customer provides full name, date of birth, address, and ID documents (electronic verification via a KYC vendor; manual review if electronic verification fails).
3. Sanctions / PEP screening runs automatically.
4. Customer is assigned a risk tier. Low-risk customers can proceed; higher-risk customers go to enhanced due diligence and manual review.
5. **No trading, no deposits, and no withdrawals until KYC is complete.**

### 6.2 AUD deposit

1. Customer links an Australian bank account (in their own name — no third-party deposits).
2. Deposit via **PayID** (near-instant, for smaller amounts) or **bank transfer** (BSB / account number, 1–2 business days).
3. AUD is held in a **segregated client-money trust account** at an Australian bank, separate from Garland's operating funds. Daily reconciliation: the trust account balance must match the ledger's total customer AUD balances.
4. Deposit limits apply (daily / monthly), based on the customer's risk tier and KYC level.

### 6.3 Buy / sell

1. Customer places a market or limit order on the order book (BTC/AUD, ETH/AUD, etc.).
2. The matching engine matches the order; the trade settles in the ledger immediately (the customer's AUD balance decreases, their crypto balance increases, and vice versa).
3. Fees are shown **before** the customer confirms the order, and are charged transparently (e.g. 0.1–0.5% per trade, depending on volume tier — to be set in the business plan).
4. The customer receives a trade confirmation with price, amount, fee, and time (in AUD).

### 6.4 Crypto withdrawal

1. Customer adds a withdrawal address — it goes on a **whitelist with a 24–48 hour delay** before it can be used.
2. Customer requests a withdrawal, confirms with 2FA and email.
3. Small withdrawals are processed from hot wallets automatically (within the hot-wallet cap). Large withdrawals require manual approval and may take 24–48 hours (cold-storage release).
4. The withdrawal is checked against sanctions lists, the Travel Rule, and transaction-monitoring rules before it is sent.
5. The customer can track the withdrawal on-chain.

### 6.5 Support

- **In-app support** (chat / ticket), with Australian business-hours coverage to start, and 24/7 for security incidents (account compromise, suspicious withdrawals).
- **Phone support** for account-security issues.
- **Complaints process:** clear, published, with IDR timeframes and AFCA details (if AFSL-licensed).
- **Self-service:** password reset (secure, with 2FA), session management, withdrawal-address management, transaction-history export, tax summary.

---

## 7. What NOT to do — why the demo must not be used for real money

This section is blunt, because the risk is real.

### 7.1 What the demo actually is

The current Garland Exchange (GitHub `mrj101-dotcom/Moelzy`) is:

- Static HTML files, with JavaScript running in the customer's browser
- Prices from CoinGecko's **public** API, with simulated prices if that fails
- A **simulated** order book (random bids/asks generated in the browser)
- **Simulated** trades, simulated balances, and trade history stored in the browser's `localStorage`
- No server, no database, no authentication, no KYC, no ledger, no wallets, no custody
- No audit, no insurance, no licence, no registration

### 7.2 What would happen if real money touched it

- **Customer funds would be lost or stolen.** There are no real wallets, so there is nowhere safe for real crypto to go. Any attempt to "add" real wallets to a static HTML file would expose private keys in the browser — a guarantee of theft.
- **There would be no record of who owns what.** Balances in `localStorage` are stored on the customer's own device, can be edited or deleted by anyone, and are not reconciled to anything. If a customer clears their browser, their "balance" disappears.
- **It would be illegal.** Operating a real exchange without AUSTRAC registration is a criminal offence. Operating without a required AFSL is a breach of the Corporations Act with serious civil and criminal penalties.
- **Joel would be personally liable.** As the operator, Joel would be responsible for customer losses, for regulatory breaches, and for tax obligations — with no company, insurance, or legal structure to protect him (unless a proper company is set up with proper advice, which is part of the real plan, not the demo).

### 7.3 What would need to change before any real funds

**Everything.** Specifically:

| Demo component | Real replacement |
|---|---|
| Static HTML, no server | Full backend (see §3), with a matching engine, ledger, and wallet service |
| `localStorage` balances | Double-entry ledger, with a real database, replication, and backups |
| Simulated order book | Real matching engine, with real customer orders |
| CoinGecko public API | Proper market-data feeds, plus Garland's own order-book prices |
| No authentication | Full authentication, 2FA, session management, and account recovery |
| No KYC | Full KYC / CDD, sanctions screening, and transaction monitoring |
| No wallets | Hot / warm / cold wallets, HSMs, multi-sig / MPC, and (ideally) a third-party custodian |
| No company | Australian Pty Ltd, directors, and a board that oversees compliance |
| No registration / licence | AUSTRAC VASP registration, and AFSL (or authorised-representative arrangement) where required |
| No audit / insurance | Independent security audit, penetration testing, SOC 2, and insurance |
| No support | Staffed support, complaints process, and AFCA membership |

**There is no shortcut.** The demo cannot be "upgraded" into a real exchange by adding a wallet or a payment button. It must be **rebuilt from scratch** as a regulated, audited system, by a team, with lawyers and auditors involved from the start.

---

## 8. Team, costs and timeline

### 8.1 Team — roles needed

A real exchange is not a one-person project. The minimum team (or outsourced equivalent) is:

| Role | Why it's needed |
|---|---|
| **Founder / CEO** (Joel) | Strategy, fundraising, and overall accountability. Cannot also be the AMLCO, the CTO, and the compliance officer. |
| **AML/CTF Compliance Officer (AMLCO)** | Legally required. Designs and runs the AML/CTF program, files reports, liaises with AUSTRAC. Must be Australian-resident, fit and proper, and resourced. |
| **Responsible Manager(s) (for AFSL)** | Fit-and-proper individuals with relevant financial-services experience, approved by ASIC. |
| **CTO / Head of Engineering** | Owns the architecture, the matching engine, and the wallet service. Must have experience building high-availability, high-security financial systems. |
| **Security lead / CISO** | Owns security, audits, penetration testing, and incident response. |
| **Backend engineers (2–4)** | Matching engine, ledger, wallet service, APIs. |
| **Frontend engineers (1–2)** | Web and mobile apps. |
| **DevOps / infrastructure (1)** | Cloud, CI/CD, monitoring, backups, disaster recovery. |
| **Compliance analyst(s) (1–2)** | KYC reviews, transaction monitoring, SMR drafting, AUSTRAC reporting. |
| **Customer support (1–2 to start)** | Support, complaints, and account-security issues. |
| **Australian financial-services lawyer** | Licensing, DAP/TCP, disclosure, and ongoing advice. Engaged from day one, not at the end. |
| **Accountant / tax adviser** | Company tax, GST, and ATO reporting. |
| **External auditor (security)** | Independent security audit and penetration testing. |
| **External auditor (financial)** | Financial audit, proof of reserves, and (if AFSL-licensed) AFSL audit requirements. |
| **Insurance broker** | Crime, specie, cyber, and professional-indemnity insurance. |

Many of these roles can be outsourced or part-time at first (e.g. a compliance consultancy acting as AMLCO, a law firm on retainer, a custodian handling wallets) — but the **accountability** cannot be outsourced. AUSTRAC and ASIC will hold Garland's directors responsible.

### 8.2 Costs — honest, rough ranges

These are **rough, indicative ranges only**, based on the scale of what is described in this plan. They are not quotes. Joel must get real quotes from lawyers, custodians, auditors, and insurers before budgeting.

| Item | Rough range (AUD) | Notes |
|---|---|---|
| Company setup, legal advice (licensing opinion, DAP analysis) | $30,000 – $100,000+ | Before any build. A licensing opinion alone can be $20,000–$50,000. |
| AUSTRAC registration (application) | No AUSTRAC fee for registration itself, but the AML/CTF program, risk assessment, and legal work to prepare it | $20,000 – $80,000 for a proper program built by a specialist |
| AFSL application (own licence) | $50,000 – $200,000+ in legal / application costs, plus ASIC fees | Excludes the cost of meeting financial-resource requirements. Can take 6–12+ months. |
| Authorised-representative arrangement (instead of own AFSL) | Lower upfront, but ongoing fees / revenue share to the licensee | The licensee will do due diligence on Garland first. |
| Platform build (matching engine, ledger, wallets, frontend, mobile) | $300,000 – $1,000,000+ | Depends on whether it is built in-house, outsourced, or bought as a white-label platform. A white-label platform is cheaper upfront but has licence fees and less control. |
| Third-party custodian (setup + annual fees) | $50,000 – $200,000+ per year | Depends on assets under custody and services. |
| KYC vendor (per-check fees) | $2 – $10 per verification, plus monthly minimums | Scales with customer numbers. |
| Security audit + penetration testing | $50,000 – $150,000 (pre-launch) | Then $30,000 – $80,000 per year ongoing. |
| SOC 2 / ISO 27001 | $30,000 – $100,000+ | Over 12–24 months. |
| Insurance (crime, cyber, PI) | $50,000 – $200,000+ per year | Highly variable; may be refused or very expensive for a new exchange. |
| Banking / payments setup | $10,000 – $50,000+ | Plus ongoing fees. Banking is not guaranteed. |
| Staff (first year, small team) | $400,000 – $800,000+ | Salaries for a small core team in Australia. |
| Ongoing compliance (AMLCO, monitoring, reporting, audits) | $100,000 – $300,000+ per year | This is a permanent cost, not a one-off. |
| **Total to launch (rough, first year)** | **$800,000 – $2,500,000+** | Wide range because the choices (own AFSL vs authorised representative, self-custody vs custodian, build vs white-label) change the cost dramatically. |

**If that number is a shock, that is the point.** A real exchange is a serious financial-services business, not a website. It needs real capital, and it needs to be funded **before** it takes a dollar of customer money. AUSTRAC and ASIC will ask how it is funded.

### 8.3 Phased timeline — realistic

| Phase | Duration | What happens | Gate (do not proceed until…) |
|---|---|---|---|
| **0. Decision & advice** | 1–2 months | Joel gets a written legal opinion on AFSL / DAP, talks to an accountant, and decides whether to proceed. Business plan and funding plan drafted. | Legal opinion received; funding identified; Joel understands the costs and risks. |
| **1. Company & licensing** | 3–6 months | Incorporate the Pty Ltd, appoint directors and AMLCO, draft the AML/CTF program and risk assessment, lodge AUSTRAC VASP registration, and (in parallel) start the AFSL process (own application or authorised-representative discussions). Start banking conversations. | AUSTRAC registration lodged; AFSL path confirmed in writing. |
| **2. Build (core platform)** | 6–12 months | Build (or configure a white-label platform): matching engine, ledger, wallet service, frontend, mobile, KYC integration, transaction monitoring, and AUSTRAC reporting. Custodian selected and integrated. | Core platform built in a test environment; no customer funds yet. |
| **3. Audit & testing** | 2–4 months | Independent security audit, penetration testing, and remediation of all material findings. End-to-end testing with real bank transfers and small crypto withdrawals (in a controlled test, with no public customers). Insurance bound. | Audit passed; insurance in place; all material findings fixed. |
| **4. Regulatory approval** | Variable — overlaps phases 1–3 | AUSTRAC registration approved; AFSL granted (or authorised-representative arrangement in force). ASIC / AUSTRAC conditions satisfied. | **Both** registrations / licences in force. Do not launch without them. |
| **5. Soft launch** | 1–3 months | Invite-only launch to a small number of customers, with low limits, close monitoring, and daily reconciliation. Fix issues before scaling. | Soft launch stable for at least 4 weeks; no material incidents; reconciliation clean. |
| **6. Public launch** | Ongoing | Public launch, with marketing, support, and ongoing compliance (monitoring, reporting, audits, renewals). | Soft launch gates passed; support staffed; incident-response plan tested. |

**Total realistic timeline: 12–24 months from a decision to proceed, to a public launch — and that assumes funding is in place, lawyers are engaged early, and no major regulatory delays.** It could be longer. Do not promise customers, investors, or Joel himself a launch date.

### 8.4 Risks

- **Regulatory risk:** the law changes (it did in 2026, and the DAF Act commences in April 2027). A product that is lawful today may need a licence tomorrow.
- **Banking risk:** banks may refuse or close accounts. Without a bank account, Garland cannot take AUD deposits.
- **Security risk:** a hack or insider theft can lose customer funds and destroy the business overnight.
- **Custody risk:** a custodian failure, a key loss, or a smart-contract bug (if any are used) can lose funds permanently.
- **Market risk:** crypto prices are volatile. Garland must not hold customer crypto as its own asset, and must not trade against its customers.
- **Reputational risk:** one incident — a hack, a regulatory action, a customer-funds issue — can end the business.
- **Funding risk:** running out of money mid-build, with no revenue, is the most common reason crypto startups fail.

---

## 9. Next steps checklist for Joel

**Do these in order. Do not skip ahead to building.**

### Immediate (this week)

- [ ] Read this plan in full, and understand §2 (licensing) and §7 (what not to do).
- [ ] **Do not** take real money, offer real trading, or tell anyone Garland is a real exchange.
- [ ] Keep the demo as a demo — it is a useful portfolio / sales template, and a useful wireframe for the real frontend.
- [ ] Decide: does Joel want to pursue a real exchange as a serious, funded business — or is the demo template (to sell for freelance work) the right project for now? Both are valid. They are different projects, with different costs.

### If Joel wants to pursue a real exchange

- [ ] **Get licensed Australian legal advice.** Find a law firm that specialises in financial services / digital assets in Australia. Ask for a written opinion on:
  - Whether Garland's planned spot trading needs an AFSL (and, from April 2027, a DAP licence)
  - Whether an Australian Market Licence is needed
  - Whether the authorised-representative route is viable, and what it would require
  - What the DAF Act means for Garland's timeline
- [ ] Talk to an **accountant / tax adviser** about company structure, GST, and ATO reporting.
- [ ] Draft a **business plan**: target customers, coins to list, fees, funding, and 3-year financial projections (AUSTRAC will ask for this).
- [ ] Talk to **2–3 custodians** and **2–3 KYC vendors** for quotes and requirements.
- [ ] Talk to **banks** — start the conversation early, and be honest about what Garland is.
- [ ] Get quotes for **security audit, penetration testing, and insurance** — and find out whether insurers will cover a new exchange at all.
- [ ] **Do not** start building the real platform until the legal opinion is in, the funding is identified, and the AUSTRAC / AFSL path is confirmed in writing.

### If Joel wants to keep it as a demo / freelance template (recommended for now)

- [ ] Keep selling the demo template — it is realistic, Aussie, AUD-first, and AU-allowed spot pairs only.
- [ ] Fix the remaining polish items (README badge, real screenshots) so it is fully ready to sell.
- [ ] Be clear in every listing that it is a **demo template, not a real exchange** — do not mislead buyers.
- [ ] Use the demo to win freelance work (e.g. building frontends for other businesses), rather than trying to operate a real exchange.

---

## 10. Sources

*All sources were consulted on 9 December 2026. The law in this area is changing — check the official AUSTRAC and ASIC pages for the current position, and get licensed legal advice before relying on any of this.*

### Official sources (read these first)

- **AUSTRAC — Register as a remittance or virtual asset service provider**
  https://www.austrac.gov.au/new-austrac/register-us/register-us-remittance-or-virtual-asset-service-provider
  — Enrolment and registration through AUSTRAC Online; cannot start providing services until registration is approved (with a transitional rule for new services applied for before 29 July 2026); AUSTRAC may take up to 90 days to assess.

- **AUSTRAC — Virtual asset service providers overview**
  https://www.austrac.gov.au/industry-and-business/your-industry/virtual-asset-service-providers/virtual-asset-service-providers-overview
  — "You must be registered with us before you can provide virtual asset services in Australia. It's illegal to provide virtual asset services in Australia without being registered." Registration must be renewed every 3 years.

- **AUSTRAC — Registration questions for virtual asset service providers**
  https://www.austrac.gov.au/new-austrac/register-us/registration-questions-virtual-asset-service-provider
  — The full list of questions AUSTRAC asks, including designated services, delivery channels, asset types, every wallet controlled by the business, deposit / withdrawal methods, limits, and expected volumes.

- **AUSTRAC — Public register makes it harder for criminals to launder money through crypto**
  https://www.austrac.gov.au/news-and-media/media-release/public-register-makes-it-harder-criminals-launder-money-through-crypto
  — DCE providers renamed to VASPs; searchable public VASP register; AUSTRAC's targeted review of the DCE register.

- **ASIC — Digital assets: Financial products and services (Information Sheet 225)**
  https://www.asic.gov.au/regulatory-resources/digital-transformation/digital-assets-financial-products-and-services
  — ASIC's guidance on how financial-services law applies to digital assets, including stablecoins, wrapped tokens, tokenised securities, staking, and digital-asset wallets.

- **ASIC — Deadline looms for digital asset businesses to apply for a licence**
  https://www.asic.gov.au/about-asic/news-centre/news-items/deadline-looms-for-digital-asset-businesses-to-apply-for-a-licence
  — AFSL application deadline 30 June 2026 before the no-action position expired; unlicensed conduct can attract fines up to 10% of annual turnover; DAP/TCP regime from April 2027.

- **ASIC — Class no-action letter for digital asset businesses (29 October 2025)**
  https://download.asic.gov.au/media/3q3jwena/asic-class-no-action-letter-for-digital-asset-businesses-published-29-october-2025.pdf
  — The terms of ASIC's no-action position, including the 30 June 2026 lodgement condition and its exclusions (crypto lending / earn products, non-cash payment facilities other than stablecoins).

### Other sources consulted

- **TRM Labs — Australia Crypto Regulation After ASIC's No-Action Period**
  https://www.trmlabs.com/resources/blog/beyond-asics-no-action-period-what-digital-asset-firms-in-australia-need-to-know
  — Three-track framework (INFO 225 / DAF Act / AML/CTF reform), key dates, and the 9 April 2027 commencement of the DAF Act.

- **Corrs Chambers Westgarth — Balancing innovation and oversight: cryptocurrency regulation in Australia**
  https://corrs.com.au/insights/balancing-innovation-and-oversight-cryptocurrency-regulation-in-australia
  — DAP and TCP as new financial products, AFSL obligations, 18-month compliance window, and the Block Earner High Court decision (June 2026).

- **Fintech Simple — Crypto License in Australia 2026: AUSTRAC, AFSL & DAF Guide**
  https://fintechsimple.com/crypto-license/australia/
  — Dual-regulator summary, de minimis thresholds (A$5,000 per customer / A$10m annual volume), and the 30 September 2026 lodgement date quoted by some advisers (see the note in §2.2.2 — ASIC's own notice uses 30 June 2026).

- **Gosai Law — The AFSL Imperative**
  https://www.gosai.law/insights/the-afsl-imperative-aus
  — DAF Act Royal Assent 8 April 2026, commencement 9 April 2027, 6-month transition to 9 October 2027, and the no-action deadline.

- **Department of Home Affairs — Changes to AML/CTF program requirements**
  https://www.homeaffairs.gov.au/criminal-justice/Pages/changes-to-amlctf-program-requirements.aspx
  — Outcomes-focused, risk-based AML/CTF program; removal of the Part A / Part B split; ML/TF risk assessment obligation.

- **Identomat — Australia Crypto & Virtual Assets Compliance Guide**
  https://www.identomat.com/compliance-guide/guide/crypto-virtual-assets-compliance-in-australia
  — VASP registration (up to 90 days, 3-year renewal, 14-day change notification), CDD, Travel Rule (from 1 July 2026, and personal-wallet reporting from 31 March 2029), and ATO reporting from 1 July 2027.

- **WealthWorks — Australia's Crypto Regulation Overhaul**
  https://wealthworks.com.au/blog/australia-crypto-regulation-aml-ctf-digital-assets-framework-march-2026
  — Expanded AML/CTF regime from 31 March 2026, KYC / transaction monitoring / SMR / 7-year record keeping, and the Travel Rule.

- **Global Law Experts — AUSTRAC registration in Australia**
  https://globallawexperts.com/news/austrac-registration-australia
  — 10-step registration process, eligibility, and AUSTRAC vs AFSL comparison.

- **Zitadelle — Australia DCE Registration 2026: AUSTRAC AML/CTF Guide**
  https://www.zitadelleag.com/services/vasp-licensing/australia-dce
  — Registration requirements, Australian director, compliance officer, AML/CTF program, business plan, and ~6-month timeline.

- **DAG — Security Standards in Digital Asset Custody**
  https://dag.com/insights/security-standards-in-digital-asset-custody
  — 95%+ cold storage, multi-signature (3-of-5), HSMs, geographic distribution, SOC 2 Type II, and insurance (crime / specie).

- **ATO — Crypto asset investments and tax**
  https://www.ato.gov.au/other-languages/information-in-other-languages/investing/crypto-asset-investments-and-tax?page=1
  — Crypto as a CGT asset; every disposal is a CGT event; staking rewards are ordinary income; keep records for every transaction.

---

*End of plan. This document is a planning guide only — not legal advice, not financial advice, and not a licence application. Joel must get licensed Australian legal advice before taking any step toward real trading.*
