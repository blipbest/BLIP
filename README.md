<p align="center">
  <img src="assets/blip-header-1500x500.png" alt="$BLIP — Ping before you ape" width="100%">
</p>

# $BLIP — Every rug leaves a blip 📡

**$BLIP** is a free rug radar for degens. Paste any token contract and Blip pings it with sonar: a 0–100 risk score with the reasons behind it, in about two seconds. No wallet, no sign-up.

🌐 **Site:** [blip.best](https://blip.best) · 🐦 [X](https://x.com/blipscanner) · 📣 [Telegram](https://t.me/Blipscanner) · 💬 [TG Chat](https://t.me/blipgroup) · 🎵 [TikTok](https://www.tiktok.com/@blip109)

---

## The scanner

Supports **BNB Chain, Ethereum, Base and Solana**. Solana addresses switch the scanner to SOL automatically.

30+ checks, grouped into six categories:

| Category | What it looks for |
|---|---|
| **Contract** | Unverified source, mint, hidden owner, reclaimable ownership, balance editing, self-destruct, proxy, gas abuse, fake or airdrop-scam tokens |
| **Trading** | Honeypot simulation, can't buy, can't sell everything, buy/sell/transfer tax, tax switch, pause, blacklist, whitelist, max-tx, cooldown, live 24h buys vs sells |
| **Liquidity** | LP locked or burned, dev holding the LP, pool age, pool depth, suspicious volume |
| **Holders** | Whale concentration (pools excluded), single whale, dev bag, holder count |
| **Deployer** | Creator wallet on security blacklists, past honeypots or malicious contracts |
| **Solana (SPL)** | Freeze authority, mint authority, mutable balances or metadata, transfer fees and hooks, frozen-by-default accounts, non-transferable tokens |

Deep liquidity (over $100k) takes a few points off the risk score, but only when no red flags were found. A big pool never hides a honeypot or unlocked LP.

Every scan can be exported as a **Sonar Report** image and shared on X.

**Data sources:** [GoPlus Security](https://gopluslabs.io) (token and address security) and [DexScreener](https://dexscreener.com) (market data). Everything runs in the visitor's browser. There's no backend and no API keys.

---

## Token

| | |
|---|---|
| **Contract (BSC)** | [`0x619b057403ff153633554b9a00a31d82efc511c1`](https://bscscan.com/token/0x619b057403ff153633554b9a00a31d82efc511c1) |
| **Supply** | 1,000,000 BLIP |
| **Tax** | 0% buy / 0% sell |
| **Liquidity** | PancakeSwap V3, 0.01% pool fee |
| **Chart** | [DexScreener](https://dexscreener.com/bsc/0x619b057403ff153633554b9a00a31d82efc511c1) · [GeckoTerminal](https://www.geckoterminal.com/bsc/pools/0x96167922f24af184dd5226e6e8ea465b85e9e846) |

**Burn schedule:** 10% of supply is burned every 90 days, with a live countdown on the site.

| # | Date (UTC) | Amount | Tx |
|---|---|---|---|
| 1 | 1 Dec 2026 | 100,000 BLIP (10%) | [view](https://bscscan.com/tx/0xdbbe076ea239dcea0f203b1204bb9c7e396108fc35fcf03dc2c8e2daf4cad667) |
| 2 | 1 Mar 2027 | 100,000 BLIP (10%) | scheduled |

> ⚠️ There's an older, unrelated "Blip Coin ($BLIP)" on BSC. Only trust the contract address above.

---

## Project structure

```
index.html       The whole site: markup, styles and scripts in one file
404.html         Not-found page
favicon.svg      Browser tab icon
netlify.toml     Netlify publish settings and security headers
assets/          Brand kit: token icon (SVG, 512, 1024) and the 1500×500 header
```

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deploy

**Netlify (recommended):** New site → Import from GitHub → pick this repo. Leave the build command empty. The publish directory is `.` (already set in `netlify.toml`). Then add `blip.best` under Domain settings.

Any static host works too (GitHub Pages, Vercel, Cloudflare Pages).

## Editing the site

All project details live in the `CONFIG` block near the bottom of `index.html`:

- `ca`: token contract address. The Buy, DexScreener and BscScan links are built from it.
- `socials`, `email`, `gecko`, `siteUrl`: links shown across the site.
- `allocation`: the supply bar in the token section.
- `burn`: the burn schedule.

**After each burn:**
1. Add the burn to `burn.burns`, with its amount, date and tx hash.
2. Move `burn.next.date` 90 days ahead.
3. Paste the lock link for the next tranche into `burn.next.lock`.
4. Commit and push. Netlify redeploys automatically.

---

## Disclaimer

$BLIP is a memecoin with no intrinsic value or expectation of financial return. Scans are automated and can miss things or flag safe tokens. Treat the score as a first look, not a verdict. Nothing here is financial advice. DYOR.

📧 team@blip.best
