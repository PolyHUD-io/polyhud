# PolyHUD (`polyhud.io`) — Security & Permissions Architecture

Last updated: December 5, 2026  
Official website: [https://polyhud.io](https://polyhud.io) · Web Terminal: [https://app.polyhud.io](https://app.polyhud.io)

---

## 1. Browser Extension (`v0.7.1`) — 100% Non-Custodial Manifest V3 Audit

The PolyHUD browser extension (Chrome, Brave, Firefox, Microsoft Edge) is strictly **read-only and non-custodial**:

| Security Property | Implementation |
|---|---|
| **Manifest Version** | Manifest V3 (`manifest_version: 3`) |
| **Requested Permissions** | `storage` only (for saving user UI preferences locally). **No** `cookies`, `tabs`, `webRequest`, `clipboardRead`, or `<all_urls>` host access. |
| **Private Keys / Seed Phrases** | **Never requested, never read, never stored.** PolyHUD cannot sign transactions or access MetaMask/Rabby/Phantom signers. |
| **DOM Isolation** | Mounted inside an isolated **Shadow DOM** container so PolyHUD styles and components never mutate Polymarket's order-signing DOM or intercept wallet prompts. |
| **Network Traffic** | Read-only HTTPS requests to public Polymarket CLOB/Data API v2 and public external odds/weather/macro endpoints (`api.polyhud.io`). Zero user tracking pixels or keyloggers. |
| **Store Review** | Independently reviewed and published on [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/mfoofbdhdhjhmnfgjejfgdihchoefgke) and [Mozilla Firefox Add-ons (AMO)](https://addons.mozilla.org/addon/polyhud/). |

---

## 2. Copy-Trading Terminal (`app.polyhud.io` & `@PolyHudBot`) — Isolated Smart Wallet Architecture

Automated 24/7 copy trading requires programmatic order signing while you are offline. To minimize risk and keep your primary wallet completely untouched, PolyHUD uses a **Dual-Plane Isolated Vault Architecture**:

1. **Zero Primary Wallet Exposure:** You never import your main MetaMask, Ledger, or Phantom seed phrase. Each copy-trading slot (`W1–W5`) uses a dedicated, isolated **Polymarket V2 Gnosis Safe** smart wallet funded only with the USDC.e you choose to allocate.
2. **Isolated Vault Signer Plane:** Signing keys never live in the web browser or public VPS. The web frontend (`app.polyhud.io`) communicates over a strict **HMAC-SHA256 authenticated private bridge** (`X-Polyhud-Bridge-Ts` + `X-Polyhud-Bridge-Sig`), and signing executes inside a localhost-isolated signer service (`polyhud-signer`) on AWS EU-West (Dublin).
3. **Zero-Trust Web Login:** `app.polyhud.io` uses short-lived (3-minute) 6-digit one-time passcodes issued by `@PolyHudBot`, HttpOnly/SameSite=Strict session cookies, CSRF tokens on all state-changing endpoints, IP brute-force rate limits, and instant Telegram login alerts with 1-tap session revocation.
4. **2FA-Protected Withdrawals:** Every withdrawal initiated from the web terminal requires explicit confirmation inside `@PolyHudBot` before any gasless Polygon USDC.e transfer is broadcast.

---

## 3. Web Utilities (`whale-tracker`, `tax-report`, `profit-calculator`)

- All public tools on `polyhud.io` are **100% read-only** and require **no wallet connection, no login, and no private keys**—only a public `0x...` Polygon address.
- `polyhud.io/tax-report` runs CSV/PDF generation locally in the browser.

---

## Responsible Disclosure

Found a security issue or bug? Email `support@polyhud.io` with reproduction steps.
