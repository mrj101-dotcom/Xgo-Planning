# Garland Exchange — Aussie Demo Crypto Exchange Template

![Demo only — no real money](https://img.shields.io/badge/demo-only-no%20real%20money-yellow)
![Currency](https://img.shields.io/badge/currency-AUD-green)
![Licence](https://img.shields.io/badge/licence-MIT-blue)

A Binance-style crypto exchange template, built for Australia. Candlestick charts, a live order book, market & limit orders, portfolio tracking and wallets — in Australian dollars, with Australian-allowed spot pairs only.

**Demo only. No real money, no real trading, no real wallets.** Every trade uses A$10,000 of virtual funds and is saved in the browser only.

## Navigation — every tab works

No dead links: every nav item and tab goes somewhere real.

| Where | What it does |
| --- | --- |
| **Trade** (`index.html`) | The trading screen — chart, order book, Buy/Sell, bottom tabs. Add `?pair=solana` to open straight onto SOL/AUD. |
| **Markets** (`markets.html`) | Full list of every AU-allowed spot pair, sortable by price / 24h % / volume / market cap, with search, watchlist and top-movers filters. Click any pair to trade it. |
| **Futures** (`futures.html`) | Honest placeholder, not a dead link: explains futures/perpetuals/leverage are disabled for Australia in this demo and links back to Spot trading, Markets and Earn. No futures trade can be placed. |
| **Alerts & Orders** (`alerts.html`) | Its own page: set price alerts for any pair, active + triggered alerts, open limit / take-profit / stop-loss orders with cancel, and full order history with CSV export. Checked against the live 1-second price. |
| **Tax & Reports** (`reports.html`) | Its own page: ATO-friendly tax summary, per-coin breakdown, withdrawals list, full transaction history, and one-click CSV exports (trades, tax summary, withdrawals). |
| **Landing** (`landing.html`) | Home page: hero, live A$ ticker, features, "Better than Binance" and "Simpler than Coinbase" comparison tables, how-it-works and what's-included, linking to every page. |
| **Earn** (`earn.html`) | Demo staking — stake coins you hold at illustrative APYs, watch simulated rewards accrue, unstake to collect them. |
| **Wallet** (`wallet.html`) | All demo wallets, plus a Withdraw section: AUD to a demo bank account via PayID or BSB, or crypto to a demo address — pending → completed, fees upfront, A$5,000 daily demo limit, cancellable while pending, downloadable withdrawals CSV. Click any wallet for its detail page (`wallet.html?coin=BTC`): balance in coins and AUD, 24h change, price, average buy price, recent transactions for that coin, demo deposit/withdraw that actually updates the balance, and a clearly labelled demo address. AUD cash has its own detail page too (`wallet.html?coin=AUD`). |
| Bottom tabs on Trade | Open Orders, Order History, Trade History, Portfolio, Wallets, Tax Summary and Alerts — all render real content. Clicking a portfolio holding or a wallet row opens that coin's wallet detail. |
| Order book & recent trades | Clicking any order-book row or recent trade fills that price into the Limit order form. |
| Landing page (`landing.html`) | Hero, features, ticker, how-it-works and what's-included, with links to Trade, Markets, Earn and Wallet. |

> **Value pitch for buyers:** a complete, professional-looking exchange front end in a single HTML file — no build step, no server, no account needed. Open it and trade in five seconds. Customise the branding, coins and starting balance in minutes, then plug in a real backend / exchange API when you're ready. Ideal as a demo, a freelance portfolio piece, a white-label starting point, or a training tool.

## Speed — the quickest exchange build

Measured locally (Python http.server, 3 runs per page, 9 Dec 2026):

| Page | Size | TTFB | Total download |
| --- | --- | --- | --- |
| `index.html` (Trade) | 93 KB | ~1.1 ms warm | ~1.3 ms |
| `landing.html` | 18 KB | ~1.1 ms | ~1.1 ms |
| `markets.html` | 20 KB | ~1.0 ms | ~1.0 ms |
| `wallet.html` | 38 KB | ~0.8 ms | ~0.9 ms |
| `alerts.html` | 21 KB | ~0.9 ms | ~1.0 ms |
| `earn.html` | 21 KB | ~0.8 ms | ~0.9 ms |
| `reports.html` | 20 KB | ~1.0 ms | ~1.1 ms |
| `futures.html` | 8 KB | ~1.0 ms | ~1.0 ms |
| **All 8 pages + README + LICENSE** | **~254 KB total** | | |

Why it's fast: no frameworks, no build step, no large images, no external JavaScript or CSS — every page is a single self-contained HTML file with inline CSS and vanilla JS at the end of the body, so the page paints before the scripts run. CoinGecko prices are cached in `sessionStorage` for 45 seconds, so repeat visits and page switches paint instantly from cache and refresh in the background (no waiting spinner). Every page preconnects to CoinGecko and prefetches the other pages, so navigation feels instant. The 1-second tick only touches the numbers that changed, with small per-tick moves and soft colour flashes, so there is no flicker or jank. Time-to-interactive for `index.html` on a local server is effectively the download + parse of a 93 KB file — a few milliseconds locally, and well under a second on a normal connection — because there is nothing heavy to wait for: no framework boot, no font downloads, no images.

## Short-term and long-term, side by side

One tap on the Trade page switches horizon — same pair, same balance, nothing to re-enter:
- **⚡ Short-term:** 1m / 5m / 15m / 1h charts, 1-second ticking, Quick Trade, take-profit / stop-loss, price alerts — fast, in-and-out.
- **🌱 Long-term:** 1D / 1W / 1M charts, HODL view (holdings, average buy, days held, long-term P/L), and demo dollar-cost averaging — set a recurring buy (e.g. A$50 weekly), pause/resume/cancel it, or run due buys now. DCA is a demo simulation only, not financial advice.

## Screenshots

> Replace these placeholders with real screenshots of `index.html` before listing it for sale.

| Trading screen | Landing page |
| --- | --- |
| ![Trading screen](docs/screenshot-trading.png) | ![Landing page](docs/screenshot-landing.png) |
| Candlestick chart, order book, Buy / Sell panel, portfolio below | Hero, live A$ ticker, features showcase |

*Screenshot files are not included yet — take them from `index.html` and `landing.html` and save them under `docs/`.*

## Live demo

1. Open `index.html` in any modern browser — that's it. No install, no build, no server.
2. Or publish with GitHub Pages: repo Settings → Pages → deploy from the `main` branch → open the Pages URL.
3. Start with the **60-second walkthrough** (▶ Try demo button, or press `W`): it shows you how to pick a pair, read the chart, place a trade and check your portfolio.
4. Your virtual balance is **A$10,000 AUD**. Use the **Reset** button in Wallets to start over.

## Features

- **Binance-style trading layout** — dark theme (`#0B0E11` / `#1E2329`, yellow `#F0B90B` accent), green-and-gold Aussie touches, top ticker bar, left market list, centre chart, right order book + trade panel, bottom orders / history / portfolio tabs.
- **Live market, real-time (1 second)** — prices, order book, recent trades and the live clock all update every 1 second around the real CoinGecko AUD price (CoinGecko refreshes in the background every 45s, so the API is not hammered — displayed prices interpolate/tick between refreshes). Per-tick moves are small so prices glide instead of jumping. Pulsing LIVE dot, live clock and scrolling ticker strip. Prices flash green on up / red on down with ▲/▼ arrows. 24h change, high, low and volume all move consistently with the price — no contradicting numbers.
- **Candlestick charts** — OHLC candles with volume bars, MA7 / MA25 moving-average lines, timeframes 1m / 15m / 1H / 4H / 1D, 24h high, low, change and volume. The current candle updates live every tick and a new candle forms about every minute.
- **Live order book** — 12 asks in red on top, 12 bids in green below, cumulative depth bars, spread in A$ and basis points. Spreads are realistic per coin: tight for BTC (2 bps) and ETH (3 bps), wider for small coins (up to 32 bps). The book reshuffles every 1 second. Click any book row or recent trade to fill price AND amount into the trade form.
- **Recent trades feed** — a new trade streams in every second, newest at top, green for buys / red for sells, with realistic A$50–A$5,000 trade sizes. Click a trade or a book row to fill price AND amount into the Limit form.
- **Market & limit orders** — buy / sell, amount slider (0–100%), amount in coins or total in AUD, live order preview. Limit orders sit in Open Orders and fill automatically when the price reaches them.
- **Portfolio & P/L** — holdings with average buy price, unrealised P/L, cash, total account value and return vs the A$10,000 start.
- **Wallets (demo)** — per-coin demo wallets, demo deposit / withdrawal of virtual AUD, and a reset button.
- **Withdrawals (demo simulation)** — withdraw AUD to a demo bank account via PayID or BSB, or crypto to a demo address (labelled NOT A REAL ADDRESS). Pending → completed in a few seconds, balances update, withdrawals appear in history and in a downloadable withdrawals CSV. Fees shown upfront (AUD free in demo; crypto network fee per coin), A$5,000 daily demo limit, cancel while pending. No real bank, no real crypto transfer, no real money.
- **Quick Trade (demo)** — one-tap market buy/sell at the live 1-second price: A$50 / A$100 / A$250 / A$500 / Max, plus Sell A$50 / A$100 / A$250 and Sell all. Immediate confirmation with execution time (e.g. Executed in 0.04s at A$75,471) and fees/slippage shown upfront. Keyboard: `1`/`2`/`3` fill A$50/A$100/A$250, `B` buy, `S` sell, `Esc` clear the form.
- **Price alerts & take-profit / stop-loss (demo)** — set a price alert for any pair (e.g. BTC/AUD above A$80,000), checked every 1-second tick, listed with edit/cancel and a triggered history. Take-profit and stop-loss are sell orders that trigger when the live price crosses your target; they live in Open Orders alongside limit orders.
- **Simple / Pro mode** — Simple hides the order book and market list for first-time users; Pro shows everything. Toggle with the button or `V`, remembered in the browser.
- **Beginner mode (simpler than Coinbase)** — one tap in the nav: buy crypto in 3 taps (pick a coin → tap A$50 → done), order book and advanced screens hidden, and a plain-English glossary on the page (market order, limit order, spread, fee, take-profit, stop-loss, DCA, HODL). Switch to Pro any time; remembered in the browser.
- **Fees clearer than Coinbase** — every trade shows a full breakdown before you confirm: live price, spread in bps and AUD, fee (draft market 0.30% / limit 0.10%), and the total AUD you pay or receive. No hidden spread, no surprise at checkout.
- **Better for Aussies than Binance and Coinbase** — AUD-first everywhere, PayID / BSB withdrawals, ATO-friendly tax summary and CSV exports, and support hours in Australian Eastern Time (AEST, 9am–5pm Mon–Fri, demo placeholder).
- **Fees upfront** — every trade preview shows the fee before you confirm. Draft rates: market (taker) 0.30%, limit / take-profit / stop-loss (maker) 0.10%. Market orders also show an estimated slippage figure from the live spread.
- **Portfolio at a glance** — total, cash, holdings value and P/L vs the A$10,000 start, always visible above the trading screen.
- **Tax summary (demo)** — Tax tab under the chart: total buys/sells, cost base, unrealised P/L, plus one-click ATO-friendly trade-history CSV and a tax-summary CSV. Indicative only, not tax advice.
- **PayID / bank transfer explainer** — Wallet page explains how AUD deposits and withdrawals would work on a real exchange (PayID/Osko instant, BSB 1–2 days, segregated trust accounts), demo only.
- **Trade history** — full history with CSV export (`Download history (.csv)`).
- **Live prices, offline fallback** — CoinGecko public API in AUD when online; clearly labelled A$ demo prices if the feed is busy, so the app never breaks.
- **Watchlist & top movers** — star coins to watch, or filter to the biggest 24h movers.
- **Light / dark mode** — dark by default, one-click light theme (button or `T`), remembered in the browser.
- **Keyboard shortcuts** — `B` buy, `S` sell, `L` limit, `M` market, `1`/`2`/`3` preset amounts A$50/A$100/A$250, `Esc` clear the trade form, `R` refresh, `T` theme, `V` Simple/Pro, `W` walkthrough, `/` search, Shift+`1`–`5` timeframes.
- **Responsive** — desktop three-column trading layout, collapsing to two columns on tablet and one column on mobile.
- **Landing page** — `landing.html`: hero, live A$ ticker, features showcase, how-it-works and what's-included, linking straight into the demo.
- **Markets page** — `markets.html`: sortable full markets list; every row is a link into Trade.
- **Wallet pages** — `wallet.html` + per-coin detail (`wallet.html?coin=BTC`): balances, transactions, demo deposit/withdraw that updates the balance.
- **Earn page** — `earn.html`: demo staking with simulated APY rewards, stake/unstake that moves coins in and out of holdings.
- **Futures page** — `futures.html`: explains futures are disabled for Australia and links back to Spot — no dead tab, no futures trade possible.

## Australian, AU-allowed spot only

All prices are in **Australian dollars (A$)** and pairs are shown as **BTC/AUD, ETH/AUD, SOL/AUD, XRP/AUD, ADA/AUD, DOGE/AUD, USDT/AUD** and similar.

Pairs included are spot pairs actually available to Australian retail accounts on Binance Australia, including BTC, ETH, SOL, XRP, BNB, USDT, USDC, DOGE, ADA, LINK, AVAX, DOT, LTC, BCH, NEAR, KAS, TRX, XLM, SHIB, HBAR, MORPHO and MemeCore.

**Spot trading only — no futures, perpetuals, derivatives or leverage.**

Excluded on purpose:

| Excluded | Why |
| --- | --- |
| Futures / perpetuals / derivatives | Not available to Australian retail accounts |
| TSLAB (tokenised Tesla stock) | Not available to Australian Binance accounts |
| ZETA (ZetaChain) | Binance Alpha only — not listed for AU trading |
| XMR (Monero) | Delisted — not traded on Binance |

## Tech stack

- **Single self-contained HTML file** (`index.html`) — HTML + CSS + vanilla JavaScript. No framework, no build step, no bundler.
- **Charts:** hand-drawn canvas candlesticks (no chart library to install).
- **Data:** CoinGecko public API (`/coins/markets`, `vs_currency=aud`, sparkline included). No API key needed. Rate limits apply — the app falls back to labelled demo prices.
- **Storage:** `localStorage` only — virtual balance, holdings, orders and history stay in the buyer's browser. Nothing is sent to a server.
- **Landing page:** `landing.html`, same stack, no dependencies.

## Customisation guide

Everything a buyer is likely to change lives in one place — the top of the `<script>` in `index.html`:

| Change | Where |
| --- | --- |
| Name / branding | `<title>`, the `.logo` text in the header, and the footer |
| Starting balance | `const START = 10000` (AUD) near the top of the script |
| Coins / pairs | The `DEMO` array (fallback prices) and `ALLOWED_AU` (the AU-allowed spot list) |
| Accent colours | The `:root` CSS variables — `--yellow`, `--green`, `--red`, `--bg`, `--panel` |
| Price feed | The CoinGecko `fetch` in `load()` — swap `vs_currency=aud` or the endpoint for another provider |
| Light theme | The `[data-theme="light"]` CSS block |

Australian spelling is used throughout (`customise`, `organisation`-style wording where applicable) — search for `customise` to find the buyer-facing copy.

## Plugging in a real backend later

The demo trade engine is deliberately isolated:

1. `load()` — replace the CoinGecko fetch with your exchange / market-data API.
2. `doTrade()` / `checkLimitOrders()` — replace the local `localStorage` trade engine with calls to your order API.
3. Wallets section — replace the demo addresses with real custody / exchange wallet calls.
4. Keep the UI exactly as-is — the chart, order book, trade panel and bottom tabs already expect `price`, `qty`, `total` and `side` in the same shape.

Do **not** present this template as a production exchange. A real-money exchange needs licensing, KYC/AML, custody, security audits and ongoing compliance — none of which this template provides.

## Project structure

```
.
├── index.html      # Trade — chart, order book, quick trade, short/long-term
├── landing.html    # Home / sales page
├── markets.html    # Full markets list — click a pair to trade it
├── wallet.html     # Wallets + per-coin detail (?coin=BTC) + withdrawals
├── alerts.html     # Alerts & Orders — price alerts, TP/SL, order history
├── earn.html       # Demo staking
├── reports.html    # Tax & Reports — ATO-friendly summary + CSV exports
├── futures.html    # Futures disabled for Australia — explainer page
├── README.md       # This file
├── LICENSE         # MIT licence
└── .gitignore
```

## Licence

MIT — see `LICENSE`. Copyright (c) 2026 mrj101-dotcom.
