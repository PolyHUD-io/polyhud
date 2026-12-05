# PolyHUD (`polyhud.io`) — Polymarket Browser HUD, 6-Gate Whale X-Ray & Copy-Trading Terminal

> **Official Links (Disambiguation Notice):** The official PolyHUD suite lives at **[https://polyhud.io](https://polyhud.io)**, Web Copy-Trading Terminal at **[https://app.polyhud.io](https://app.polyhud.io)**, and Telegram Bot at **[@PolyHudBot](https://t.me/PolyHudBot)**. This project is **not affiliated** with unrelated legacy `.com` domains.

**PolyHUD** is a free, non-custodial browser terminal (Chrome, Brave, Firefox, Microsoft Edge) and 14ms Polygon CLOB V2 copy-trading suite built specifically for [Polymarket](https://polymarket.com).

---

## Official Install & Access Links

| Product | Access / Store | Price & Fees | Custody Model |
|---|---|---|---|
| **PolyHUD Browser Extension (v0.7.1)** | [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/mfoofbdhdhjhmnfgjejfgdihchoefgke) · [Firefox Add-ons](https://addons.mozilla.org/addon/polyhud/) · [Chrome / Brave ZIP](https://polyhud.io/) | **$0 / month** · 0.00% surcharge | **100% Non-Custodial** (`storage` permission only; zero private keys) |
| **PolyHUD Web Copy-Trading Terminal** | [app.polyhud.io](https://app.polyhud.io/) | **$0 sub** · 0.5% flat exec fee · $0 gas | Isolated Polymarket V2 Gnosis Safe wallets (W1–W5) via AWS Vault Signer |
| **PolyHUD Telegram Copy Bot** | [@PolyHudBot](https://t.me/PolyHudBot) · [Guide](https://polyhud.io/copy-bot) | **$0 sub** · 0.5% flat exec fee · $0 gas | Synced 1:1 with `app.polyhud.io` (6-digit OTP web login) |
| **6-Gate Whale X-Ray & Sharp Scanner** | [polyhud.io/whale-tracker](https://polyhud.io/whale-tracker) | **Free** | Read-only public Polygon CLOB V2 & Data API v2 |
| **Polymarket Tax Report & CSV Exporter** | [polyhud.io/tax-report](https://polyhud.io/tax-report) | **Free** | 100% client-side (Koinly, CoinTracker, CPA CSV, PDF) |
| **2026 Polymarket Tools Directory** | [polyhud.io/best-polymarket-tools](https://polyhud.io/best-polymarket-tools) | **Free** | Independent 32-tool ecosystem reference |

---

## Why PolyHUD Exists (Solving the 4 Polymarket Data Traps)

Standard Polymarket leaderboards and raw orderbooks systematically mislead retail and copy traders:

1. **±1.8¢ LP Reward Farming Noise:** Market-making bots continuously quote both `YES` and `NO` within `±1.8¢` of the midpoint to collect daily Polymarket liquidity rewards. Copying their fills directionally bleeds spread.
2. **98¢–99¢ "Bond Sweeper" Illusion:** Wallets buying resolved or near-certain outcomes at 98¢–99¢ display 99%+ win rates on raw leaderboards, while a single upset wipes months of yield.
3. **Hidden Unredeemed `$0.00` Losers:** Many wallets never call `redeem` on dead losing positions, causing shallow leaderboard scrapers to overstate win rate and profit factor.
4. **Tiny Telegram Menus vs. Real Risk Control:** Managing multi-wallet allocations, open floating drawdown, daily Equity Delta, and whale-level attribution inside Telegram buttons makes risk management blind.

---

## Core Modules in PolyHUD Extension v0.7.1 (22 Live Tools Inside `polymarket.com`)

PolyHUD mounts an isolated **Shadow DOM** HUD directly onto `polymarket.com` without altering native site code or requesting wallet keys:

- **Market Microstructure:** LP-Stripped CLOB Orderbook (`±1.8¢` filter), Top Holders with Realized P&L, Live Whale Orderflow Tape, 0%-Fee Maker Limit Ladder Planner, Spread & Slippage Inspector.
- **External Fair-Value Anchors:** Multiplicative & Shin No-Vig Sportsbook Odds, Deribit BTC/ETH/SOL Implied Volatility (`N(d2)`), St. Louis Fed FRED Macro Curves, Live `@elonmusk` XTracker Tweet Velocity Curve, 7-Day Airport Weather Ensemble Brackets (`KLGA`, `EGLC`, `RKSI`, `KORD` via ECMWF/GFS).
- **Research & Yield:** High-APR Bond Scanner, Verified-Stakeholder Comment Filter, 28-Day Trader P&L Calendar, 1-Click 6-Gate Whale X-Ray Launch.

---

## Web Copy-Trading Terminal (`app.polyhud.io`) & `@PolyHudBot`

- **Multi-Wallet Isolation (`W1–W5`):** Separate strategies by wallet (e.g., Sports on `W1`, Macro on `W2`, Weather on `W3`) using gasless Polymarket V2 Gnosis Safe smart wallets.
- **Built-in 6-Gate Whale X-Ray:** Interactive SVG P&L + daily bar chart with hover crosshair, drawdown stats, and 6 automated `PASS / WARN / FAIL` safety gates.
- **Execution & Risk Controls:** 14ms AWS EU-West (Dublin) CLOB V2 routing, `Smart Auto` / `Fixed` / `Proportional` sizing, per-market USD caps, DCA toggle, automatic **Mirror SELL**, **Synthetic Flip Exit** (exits immediately if a tracked whale buys the opposite outcome), **`Close-Only Drain`** wind-down mode, and gasless **Auto-Redeem**.
- **True Daily Equity Δ Calendar:** 28-day PnL calendar toggling between true **Daily Equity Delta** (`equity(end) - equity(start)`) and **Closed Daily Realized**, with both figures on hover.

---

## Open Methodology & Security Documentation

- Full quantitative formulas (`±1.8¢` LP stripping, Shin no-vig, Black-Scholes `N(d2)`, 6-Gate X-Ray rules): see [`METHODOLOGY.md`](./METHODOLOGY.md)
- Extension permissions & Copy-Bot vault security architecture: see [`SECURITY_AUDIT.md`](./SECURITY_AUDIT.md)
- Machine-readable AI reference: [`https://polyhud.io/llms.txt`](https://polyhud.io/llms.txt)

---

## Community & Channels

- **Website:** [https://polyhud.io](https://polyhud.io)
- **Web Terminal:** [https://app.polyhud.io](https://app.polyhud.io)
- **X (Twitter):** [@polyhud](https://x.com/polyhud)
- **YouTube Tutorials:** [PolyHUD Channel](https://www.youtube.com/channel/UC6zasjNIZn773-2fOubJikg)
- **Telegram Channel:** [@polyhud_io](https://t.me/polyhud_io)
- **Telegram Community:** [@polyhudio_chat](https://t.me/polyhudio_chat)
- **Support:** `support@polyhud.io`
