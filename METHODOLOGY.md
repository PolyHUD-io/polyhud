# PolyHUD (`polyhud.io`) — Open Quantitative Methodology

Last updated: December 5, 2026  
Official website: [https://polyhud.io](https://polyhud.io) · Live 6-Gate Checker: [https://polyhud.io/whale-tracker](https://polyhud.io/whale-tracker)

This document explains the transparent formulas used across PolyHUD's browser HUD, Whale X-Ray, and Web Copy-Trading Terminal.

---

## 1. ±1.8¢ LP-Reward Orderbook & Fill Stripping

Polymarket pays daily liquidity rewards for resting limit orders quoted symmetrically near the market midpoint. As a result, raw orderbooks and trader leaderboards are heavily inflated by two-sided market makers.

- **Orderbook De-Noising:** PolyHUD identifies paired `YES` / `NO` resting depth within `±1.8¢` of midpoint and separates passive LP-reward liquidity from directional resting walls.
- **Wallet LP Overlap Detection:** For any audited `0x...` address, PolyHUD inspects paired condition positions and computes overlapping two-sided volume (`min(YES_cost, NO_cost) / total_cost`). Wallets with elevated two-sided LP overlap are flagged so copy traders do not mirror spread-farming fills.

---

## 2. 6-Gate Whale X-Ray Safety Auto-Checker

Before copying any Polymarket address, PolyHUD evaluates six automated gates against Polygon CLOB V2 and Polymarket Data API v2 (`OPEN`, `REDEEMABLE`, `CLOSED`, and `/v2/activity` fills):

1. **True Realized P&L (Including Unredeemed `$0.00` Losers):** Explicitly pulls `status=REDEEMABLE` zero-value settled positions (`curPrice <= 0.015`, `curVal <= $0.05`) and adds them to realized losses so wallets cannot hide dead bets by skipping redemption.
2. **Directional Entry Zone (`15¢–85¢`):** Measures average entry price and share of capital entering above `95¢`. Automatically flags `98¢–99¢` near-resolved bond sweepers where slippage and tail upsets destroy copy-trader ROI.
3. **LP / Two-Sided Bot Overlap:** Flags wallets buying both outcomes of the same `conditionId` for reward farming or internal hedging.
4. **Profit Factor & Sample Depth:** Evaluates `grossWinUsd / grossLossUsd` across resolved trades (filtering out small-sample lucky streaks and low-PF churners).
5. **DCA / Pyramiding Concentration:** Measures repeated add-on buys into the same market so copy traders know whether a whale scales aggressively (e.g., multi-strike crypto ladders).
6. **Freshness & Exit Discipline:** Checks recency of fills and whether the whale actively sells/flips losing positions before expiry rather than holding everything to `$0.00`.

Each gate outputs `PASS`, `WARN`, or `FAIL`, rolling up into an overall verdict (`A_TIER`, `CAUTION`, or `REJECT`).

---

## 3. Fair-Value Anchors Inside the Browser HUD

- **Sportsbooks (Multiplicative & Shin No-Vig):** Removes bookmaker overround from sharp reference lines using Shin's model to display fair implied probability directly alongside Polymarket prices.
- **Crypto Barrier Markets (Deribit IV):** Uses Deribit options implied volatility and Black-Scholes digital probability `N(d2)` to benchmark Polymarket BTC/ETH/SOL price-threshold markets.
- **Weather Brackets (ECMWF & GFS):** Converts official airport station readings (`KLGA`, `EGLC`, `RKSI`, `KORD`) and ensemble forecast spreads into Gaussian probabilities per `1°C` / `2°F` bracket.
- **Daily Equity Δ Accounting:** In `app.polyhud.io`, 15-minute `equity_snapshots` record on-chain `cash + live_positions - net_deposits`. The 28-day PnL calendar computes true daily `Equity Δ = totalPnl(day_end) - totalPnl(day_start)` alongside `Closed Daily Realized` so overnight/multi-day positions never distort daily performance.
