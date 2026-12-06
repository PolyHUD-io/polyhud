<div align="center">

<a href="https://polyhud.io">
  <img src="https://polyhud.io/og-card.jpg" alt="PolyHUD — Polymarket Browser Extension, Whale X-Ray, Copy-Trading Terminal & BTC 5-Min Rust Bot" width="100%" />
</a>

# PolyHUD (`polyhud.io`)

**Polymarket Browser HUD, 6-Gate Whale X-Ray, 14ms Copy-Trading Terminal & BTC 5-Min Rust Trading Bot**

[![Website](https://img.shields.io/badge/Website-polyhud.io-2e5bff?style=for-the-badge&logo=googlechrome&logoColor=white)](https://polyhud.io)
[![Web Terminal](https://img.shields.io/badge/Web%20Terminal-app.polyhud.io-10b981?style=for-the-badge&logo=vercel&logoColor=white)](https://app.polyhud.io)
[![BTC 5-Min Bot](https://img.shields.io/badge/BTC%205--Min%20Bot-Rust%204%C2%B5s-f0945d?style=for-the-badge&logo=rust&logoColor=white)](https://polyhud.io/btc-bot)
[![Telegram Bot](https://img.shields.io/badge/Telegram-@PolyHudBot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/PolyHudBot)
[![Edge Add-ons](https://img.shields.io/badge/Edge-Install%20v0.7.1-0078D7?style=for-the-badge&logo=microsoftedge&logoColor=white)](https://microsoftedge.microsoft.com/addons/detail/mfoofbdhdhjhmnfgjejfgdihchoefgke)
[![Firefox Add-ons](https://img.shields.io/badge/Firefox-Install%20v0.7.1-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white)](https://addons.mozilla.org/addon/polyhud/)

![Manifest V3](https://img.shields.io/badge/Manifest%20V3-Read--Only%20Storage%20Only-34d399?style=flat-square)
![Extension Price](https://img.shields.io/badge/Extension-$0%20Forever%20%C2%B7%200%25%20Fee-2e5bff?style=flat-square)
![Copy Bot Latency](https://img.shields.io/badge/CLOB%20V2%20Latency-14ms%20AWS%20Dublin-38bdf8?style=flat-square)
![BTC 5m Rust Engine](https://img.shields.io/badge/BTC%205m%20Engine-4%C2%B5s%20Rust%20%C2%B7%200%25%20Maker-f0945d?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-94a3b8?style=flat-square)

</div>

> ⚠️ **Official Domain Disambiguation:** The official PolyHUD suite lives exclusively at **[https://polyhud.io](https://polyhud.io)**, Web Copy-Trading Terminal at **[https://app.polyhud.io](https://app.polyhud.io)**, BTC 5-Min Rust Trading Bot at **[https://polyhud.io/btc-bot](https://polyhud.io/btc-bot)**, Telegram Bot at **[@PolyHudBot](https://t.me/PolyHudBot)**, and this GitHub organization **`PolyHUD-io`**. PolyHUD is **not affiliated** with unrelated legacy `.com` websites.

---

## 🚀 Official Access & Install Links

| Product | Access / Store | Price & Fees | Security / Custody |
|---|---|---|---|
| 🧩 **PolyHUD Extension (v0.7.1)** | [Edge Store](https://microsoftedge.microsoft.com/addons/detail/mfoofbdhdhjhmnfgjejfgdihchoefgke) · [Firefox Add-ons](https://addons.mozilla.org/addon/polyhud/) · [Chrome / Brave ZIP](https://polyhud.io/) | **$0 / month** · 0.00% surcharge | **100% Non-Custodial** (`storage` permission only; zero private keys) |
| 🖥️ **Web Copy-Trading Terminal** | [app.polyhud.io](https://app.polyhud.io/) | **$0 sub** · 0.5% flat exec fee · $0 gas | Isolated Polymarket V2 Gnosis Safe wallets (`W1–W5`) via AWS Vault Signer |
| 🤖 **Telegram Copy-Trading Bot** | [@PolyHudBot](https://t.me/PolyHudBot) · [Docs](https://polyhud.io/copy-bot-docs) | **$0 sub** · 0.5% flat exec fee · $0 gas | Synced 1:1 with `app.polyhud.io` (6-digit OTP web login) |
| 🦀 **BTC 5-Min Up/Down Rust Bot** | [polyhud.io/btc-bot](https://polyhud.io/btc-bot) *(Early Access Wave #1)* | **$0/mo (1.0% fee)** or **Pro $99/mo (0.5% fee)** | Single-account EVA 2.0 web cabinet · 100% Non-Custodial V2 wallet |
| 🐋 **6-Gate Whale X-Ray Scanner** | [polyhud.io/whale-tracker](https://polyhud.io/whale-tracker) | **Free** | Read-only public Polygon CLOB V2 & Data API v2 (`0x`, `@user`, URL) |
| 🧾 **Polymarket Tax & CSV Export** | [polyhud.io/tax-report](https://polyhud.io/tax-report) | **Free** | 100% client-side (Koinly, CoinTracker, CPA CSV, PDF) |
| 🌦️ **Live Weather Markets Odds** | [polyhud.io/weather-markets](https://polyhud.io/weather-markets) | **Free** | Live Gamma API odds + ECMWF/GFS airport ensemble forecasts |
| 🐦 **Live Elon Tweet Counter** | [polyhud.io/elon-tweet-counter](https://polyhud.io/elon-tweet-counter) | **Free** | Real-time `xtracker.polymarket.com` velocity & bracket pricing |
| 🧮 **Implied Probability Calculator** | [Chrome Web Store](https://chromewebstore.google.com/detail/implied-probability-fair/hagmgaeoklkeeodoadcnijkejojgicla) | **Free** | Official PolyHUD companion extension (fair odds & no-vig math) |
| 📚 **2026 Polymarket Tools Directory** | [polyhud.io/best-polymarket-tools](https://polyhud.io/best-polymarket-tools) | **Free** | Independent 32-tool Polymarket ecosystem comparison |

---

## 🦀 Polymarket BTC 5-Minute Up/Down Rust Trading Bot (`polyhud.io/btc-bot`)

<p align="center">
  <a href="https://polyhud.io/btc-bot">
    <img src="https://polyhud.io/btc-bot-assets/og-rust-crab-16x9.jpg?v=3" alt="PolyHUD BTC 5-Minute Up/Down Rust Trading Bot" width="90%" />
  </a>
</p>

Dedicated automated **Rust trading engine** purpose-built for Polymarket's highest-activity 24/7 crypto market — **Bitcoin Up or Down — 5 Minutes (`btc-updown-5m`)**:

- **⚡ 4µs Rust Core in AWS Dublin (`~7.5ms` CLOB WS):** Computes fair probabilities directly beside Polymarket's matching engine instead of reacting seconds late.
- **📡 Multi-Venue Fast Proxy + 60s TWAP Sync:** Blends real-time Binance, Coinbase, and Polymarket CLOB L2 orderbooks while tracking Polymarket's official final-60-second settlement rule (`btc-usd-twap-60s-streams`).
- **🛡️ 0.00% Post-Only Maker Execution + Daily Calibration:** Avoids up to 1.25% crypto Taker fees, qualifies for Polymarket Maker Rebates, and automatically recalibrates volatility floor, spreads, and skew limits daily.
- **🖥️ Single-Account EVA 2.0 Web Cabinet:** Live balance, active 5-minute countdown, Post-Only quotes, hard daily stop-loss, full settled round ledger, and instant 1-click **Pause** — 100% non-custodial in your own Polymarket V2 wallet.
- **💎 Transparent Pricing:** Start free on **Pay-As-You-Go (`$0/mo · 1.0% fee`)**, or cut execution fees in half with **Pro (`$99/mo · 0.5% fee`)** / **Dedicated AWS Node (`$299/mo · 0.5% fee`)**. Reserve a Wave #1 slot via **[polyhud.io/btc-bot](https://polyhud.io/btc-bot)** or **[@PolyHudBot](https://t.me/PolyHudBot?start=btcbot_direct)**.

---

## 📸 Live Preview Inside `polymarket.com`

<table>
  <tr>
    <td width="50%">
      <img src="https://polyhud.io/panels/dark-02-orderbook.png" alt="LP-Stripped Orderbook" />
      <p align="center"><sub><b>LP-Stripped CLOB Orderbook</b> — removes ±1.8¢ symmetric market-maker walls</sub></p>
    </td>
    <td width="50%">
      <img src="https://polyhud.io/panels/dark-04-whales.png" alt="Whale Orderflow & X-Ray" />
      <p align="center"><sub><b>Whale Tape & 6-Gate X-Ray</b> — isolates directional 15¢–85¢ sharps</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="https://polyhud.io/panels/dark-01-bookmaker.png" alt="No-Vig Sportsbook Fair Odds" />
      <p align="center"><sub><b>Shin No-Vig Bookmaker Odds</b> — compares Polymarket asks vs sharp lines</sub></p>
    </td>
    <td width="50%">
      <img src="https://polyhud.io/panels/dark-10-ladder.png" alt="0%-Fee Maker Limit Ladder" />
      <p align="center"><sub><b>0%-Fee Maker Ladder</b> — stages 3-rung resting limit orders directly on CLOB V2</sub></p>
    </td>
  </tr>
</table>

---

## 🎯 Why PolyHUD Exists (Solving 4 Polymarket Data Traps)

Standard Polymarket leaderboards and raw orderbooks systematically mislead retail and copy traders:

1. **🧱 ±1.8¢ LP Reward Farming Noise:** Market-making bots continuously quote both `YES` and `NO` within `±1.8¢` of the midpoint to collect daily Polymarket liquidity rewards. Copying their fills directionally bleeds spread.
2. **🎯 98¢–99¢ "Bond Sweeper" Illusion:** Wallets buying near-certain outcomes at 98¢–99¢ display 99%+ win rates on raw leaderboards, while a single upset wipes months of yield.
3. **👻 Hidden Unredeemed `$0.00` Losers:** Many wallets never call `redeem` on dead losing positions, causing shallow leaderboard scrapers to overstate win rate and profit factor.
4. **📱 Tiny Telegram Menus vs. Real Risk Control:** Managing multi-wallet allocations, open floating drawdown, daily Equity Delta, and whale-level attribution inside Telegram buttons makes risk management blind.

---

## 🤖 Web Copy-Trading Terminal (`app.polyhud.io`) & `@PolyHudBot`

<p align="center">
  <a href="https://app.polyhud.io">
    <img src="https://polyhud.io/bot-welcome-og.png" alt="PolyHUD Copy-Trading Terminal & @PolyHudBot" width="88%" />
  </a>
</p>

- **🔐 Multi-Wallet Isolation (`W1–W5`):** Separate strategies by wallet (e.g., Sports on `W1`, Macro on `W2`, Weather on `W3`) using gasless Polymarket V2 Gnosis Safe smart wallets.
- **🔬 Built-in 6-Gate Whale X-Ray:** Interactive P&L + daily bar chart (`All-Time / 1Y / 90D / 30D`), max drawdown stats, and 6 automated `PASS / WARN / FAIL` safety gates before you allocate capital.
- **⚡ 14ms AWS EU-West (Dublin) Execution:** `Smart Auto` / `Fixed` / `Proportional` sizing, per-market USD caps, **No-DCA Shield**, Early-Exit protection, automatic **Mirror SELL**, **Synthetic Flip Exit**, **`Close-Only Drain`** wind-down mode, 1-Click Verified Packs, and gasless **Auto-Redeem**.
- **📅 True Daily Equity Δ Calendar:** 28-day PnL calendar toggling between true **Daily Equity Delta** (`equity(end) - equity(start)`) and **Closed Daily Realized**, showing both figures on hover.

---

## 🧠 Core Modules in PolyHUD Extension v0.7.1 (22 Live Tools)

PolyHUD mounts an isolated **Shadow DOM** HUD directly inside `polymarket.com` without altering native site code or requesting wallet keys:

- **📊 Market Microstructure:** LP-Stripped CLOB Orderbook (`±1.8¢` filter), Top Holders with Realized P&L, Live Whale Orderflow Tape, 0%-Fee Maker Limit Ladder Planner, Spread & Slippage Inspector.
- **📡 External Fair-Value Anchors:** Multiplicative & Shin No-Vig Sportsbook Odds, Deribit BTC/ETH/SOL Implied Volatility (`N(d2)`), St. Louis Fed FRED Macro Curves, Live `@elonmusk` XTracker Tweet Velocity Curve, 7-Day Airport Weather Ensemble Brackets (`KLGA`, `EGLC`, `RKSI`, `KORD` via ECMWF/GFS).
- **🧭 Research & Yield:** High-APR Bond Scanner, Verified-Stakeholder Comment Filter, 28-Day Trader P&L Calendar, 1-Click 6-Gate Whale X-Ray Launch.

---

## 🛡️ Open Methodology & Security Documentation

- 📐 Quantitative formulas (`±1.8¢` LP stripping, Shin no-vig, Black-Scholes `N(d2)`, 6-Gate X-Ray rules): **[`METHODOLOGY.md`](./METHODOLOGY.md)**
- 🔒 Extension Manifest V3 permissions audit & Copy-Bot vault security architecture: **[`SECURITY_AUDIT.md`](./SECURITY_AUDIT.md)**
- 🤖 Machine-readable AI reference: **[`https://polyhud.io/llms.txt`](https://polyhud.io/llms.txt)** · **[`https://polyhud.io/llms-full.txt`](https://polyhud.io/llms-full.txt)**

---

## 🌐 Official Community & Links

- 🌍 **Website:** [https://polyhud.io](https://polyhud.io)
- 🖥️ **Web Copy Terminal:** [https://app.polyhud.io](https://app.polyhud.io)
- 🦀 **BTC 5-Min Rust Bot:** [https://polyhud.io/btc-bot](https://polyhud.io/btc-bot)
- 🤖 **Telegram Bot:** [@PolyHudBot](https://t.me/PolyHudBot)
- 𝕏 **X (Twitter):** [@polyhud](https://x.com/polyhud)
- ▶️ **YouTube Tutorials:** [@PolyHUDio](https://www.youtube.com/channel/UC6zasjNIZn773-2fOubJikg)
- 📣 **Telegram Channel:** [@polyhud_io](https://t.me/polyhud_io)
- 💬 **Community Chat:** [@polyhudio_chat](https://t.me/polyhudio_chat)
- ✉️ **Support:** `support@polyhud.io`
