# Meridian Exchange — Aussie Demo Crypto Exchange Template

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
| **Earn** (`earn.html`) | Demo staking — stake coins you hold at illustrative APYs, watch simulated rewards accrue, unstake to collect them. |
| **Wallet** (`wallet.html`) | All demo wallets. Click any wallet for its detail page (`wallet.html?coin=BTC`): balance in coins and AUD, 24h change, price, average buy price, recent transactions for that coin, demo deposit/withdraw that actually updates the balance, and a clearly labelled demo address. AUD cash has its own detail page too (`wallet.html?coin=AUD`). |
| Bottom tabs on Trade | Open Orders, Order History, Trade History, Portfolio and Wallets — all render real content. Clicking a portfolio holding or a wallet row opens that coin's wallet detail. |
| Order book & recent trades | Clicking any order-book row or recent trade fills that price into the Limit order form. |
| Landing page (`landing.html`) | Hero, features, ticker, how-it-works and what's-included, with links to Trade, Markets, Earn and Wallet. |

> **Value pitch for buyers:** a complete, professional-looking exchange front end in a single HTML file — no build step, no server, no account needed. Open it and trade in five seconds. Customise the branding, coins and starting balance in minutes, then plug in a real backend / exchange API when you're ready. Ideal as a demo, a freelance portfolio piece, a white-label starting point, or a training tool.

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
- **Live market, Binance-style** — prices tick every 2.5 seconds around the real CoinGecko AUD price (CoinGecko refreshes in the background every 45s), with a pulsing LIVE dot, a live clock and a scrolling ticker strip. Prices flash green on up / red on down with ▲/▼ arrows. 24h change, high, low and volume all move consistently with the price — no contradicting numbers.
- **Candlestick charts** — OHLC candles with volume bars, MA7 / MA25 moving-average lines, timeframes 1m / 15m / 1H / 4H / 1D, 24h high, low, change and volume. The current candle updates live every tick and a new candle forms about every minute.
- **Live order book** — 12 asks in red on top, 12 bids in green below, cumulative depth bars, spread in A$ and basis points. Spreads are realistic per coin: tight for BTC (2 bps) and ETH (3 bps), wider for small coins (up to 32 bps). The book reshuffles every 2.5 seconds.
- **Recent trades feed** — a new trade streams in every few seconds, newest at top, green for buys / red for sells, with realistic A$50–A$5,000 trade sizes. Click a trade or a book row to fill that price into the Limit form.
- **Market & limit orders** — buy / sell, amount slider (0–100%), amount in coins or total in AUD, live order preview. Limit orders sit in Open Orders and fill automatically when the price reaches them.
- **Portfolio & P/L** — holdings with average buy price, unrealised P/L, cash, total account value and return vs the A$10,000 start.
- **Wallets (demo)** — per-coin demo wallets, demo deposit / withdrawal of virtual AUD, and a reset button.
- **Trade history** — full history with CSV export (`Download history (.csv)`).
- **Live prices, offline fallback** — CoinGecko public API in AUD when online; clearly labelled A$ demo prices if the feed is busy, so the app never breaks.
- **Watchlist & top movers** — star coins to watch, or filter to the biggest 24h movers.
- **Light / dark mode** — dark by default, one-click light theme (button or `T`), remembered in the browser.
- **Keyboard shortcuts** — `B` buy, `S` sell, `L` limit, `M` market, `R` refresh, `T` theme, `W` walkthrough, `1`–`5` timeframes, `Esc` close.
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
├── index.html      # The full exchange (trading screen)
├── landing.html    # Sales / landing page
├── markets.html    # Full markets list — click a pair to trade it
├── wallet.html     # Wallets + per-coin detail (?coin=BTC)
├── earn.html       # Demo staking
├── futures.html    # Futures disabled for Australia — explainer page
├── README.md       # This file
├── LICENSE         # MIT licence
└── .gitignore
```

## Licence

MIT — see `LICENSE`. Copyright (c) 2026 mrj101-dotcom.
