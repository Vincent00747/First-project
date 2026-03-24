# PULSE — Stock Market Dashboard

A minimal, premium stock market dashboard. Works as a **single HTML file** — no build step, no npm, no server required.

---

## 🚀 Quick Start (Zero Setup)

Just open `index.html` in your browser. That's it.

```bash
# Option 1: Open directly
open index.html

# Option 2: Serve locally (avoids some CORS limits)
npx serve .
# or
python3 -m http.server 8080
```

---

## 📊 Real Data Setup (Recommended)

The app tries Yahoo Finance via an AllOrigins CORS proxy. For the most reliable data:

### Option A: Use the App As-Is
- Opens automatically with **realistic simulated data**
- All prices update every 15 seconds
- Gainers/losers, watchlist, charts all work

### Option B: Get Real Yahoo Finance Data
The app already uses Yahoo Finance's public API via a CORS proxy (`api.allorigins.win`).
This works most of the time with no API key needed.

### Option C: Use Finnhub (Most Reliable)
1. Sign up free at **https://finnhub.io** (no credit card)
2. Copy your API key
3. In `index.html`, find line:
   ```js
   const FINNHUB_KEY = 'demo';
   ```
4. Replace `'demo'` with your key

---

## ✨ Features

| Feature | Status |
|---------|--------|
| Market Overview (S&P, NASDAQ, Dow) | ✅ |
| All Stocks Table (70+ symbols) | ✅ |
| Live Search + Instant Filter | ✅ |
| Dark / Light Mode | ✅ |
| Watchlist (localStorage) | ✅ |
| Stock Detail Modal + Chart | ✅ |
| Trade Button → Yahoo Finance | ✅ |
| Auto Refresh (15 seconds) | ✅ |
| Ticker Tape | ✅ |
| Loading Skeletons | ✅ |
| Keyboard: ⌘K to search, ESC to close | ✅ |

---

## 🏗️ File Structure

```
stockapp/
└── index.html    ← Entire app (HTML + CSS + JS, ~600 lines)
```

Single file = easy to deploy anywhere:
- GitHub Pages
- Vercel (drag & drop)
- Netlify Drop
- Any static host

---

## 🎨 Tech Used

- **Tailwind CSS** (CDN) — utility styling
- **Chart.js** (CDN) — intraday price chart in modal
- **DM Sans + DM Mono** (Google Fonts) — clean typography
- **Yahoo Finance Public API** — stock quotes
- **AllOrigins** — CORS proxy for browser requests
- **localStorage** — watchlist persistence

No npm. No build tools. No backend.

---

## ⚠️ Notes

- Yahoo Finance's public endpoints may occasionally rate-limit browser requests
- When API fails, the app falls back to **realistic simulated prices** automatically
- For production use, consider a backend proxy or a paid data API
