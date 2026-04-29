# CTA Timer Pro — Mobile PWA

A Progressive Web App replicating Steve Van Metre's CTA Timer Pro
trend-following signal screener, with optional Yahoo Finance data.

## Files
- `index.html` — the full app
- `manifest.json` — PWA manifest (makes it installable)
- `sw.js` — service worker (offline support)
- `icon-192.svg` / `icon-512.svg` — app icons

---

## 📱 How to Install on Your Phone

### Option A — Host on GitHub Pages (FREE, recommended)

1. Create a free account at https://github.com
2. Create a new repository called `cta-timer`
3. Upload all 5 files (index.html, manifest.json, sw.js, icon-192.svg, icon-512.svg)
4. Go to Settings → Pages → Source: "Deploy from branch: main"
5. Your app is live at: `https://YOUR-USERNAME.github.io/cta-timer/`

**Install on iPhone:**
- Open the URL in Safari
- Tap the Share button (box with arrow)
- Tap "Add to Home Screen"
- Tap "Add"

**Install on Android:**
- Open the URL in Chrome
- Tap the menu (⋮)
- Tap "Add to Home Screen" or "Install app"

---

### Option B — Host on Netlify (FREE, drag-and-drop)

1. Go to https://netlify.com and sign up free
2. Drag the entire folder onto the Netlify dashboard
3. Get an instant URL like `https://xyz123.netlify.app`
4. Install from phone browser as above

---

### Option C — Run locally on your computer + access from phone

Requires Node.js installed:

```bash
cd cta-timer-pro-pwa
npx serve .
```

Then open `http://YOUR-COMPUTER-IP:3000` on your phone
(both must be on the same WiFi network).

---

## 🔌 Connecting to Yahoo Finance

Yahoo Finance has no official public API. The app uses a **CORS proxy**
to relay requests. Here's how to enable it:

1. Open the app → tap **⚙️ SETTINGS**
2. Toggle **"Use Real Yahoo Finance Data"** ON
3. Choose a proxy:
   - **corsproxy.io** — free, works for personal use
   - **allorigins.win** — free alternative
4. Tap **Save & Refresh Data**

### ⚠️ Proxy Reliability
Free proxies can go down or get rate-limited. For a personal-use app,
corsproxy.io works well for 29 ETFs. If you see errors, switch proxies
or try refreshing later.

### For more reliable data (optional)
- Sign up at https://rapidapi.com/apidojo/api/yahoo-finance1
- Free tier: 500 requests/month
- You'd need to modify the `fetchYahooHistory()` function in index.html
  to use the RapidAPI endpoint and add your API key header

---

## 📊 Signals Explained

| Signal | Description |
|--------|-------------|
| **200 SMA** | Price above 200-day SMA = CTAs positioned long |
| **Bravo9** | 9-day SMA rising + above EMA(20) + above SMA(180) |
| **50/200 Cross** | Golden cross = bullish, Death cross = bearish |
| **3M Momentum** | Positive 3-month return |
| **20 SMA** | Price above 20-day SMA (short-term trend) |

Score: 5/5 = Strong Bull, 4/5 = Bull, 3/5 = Neutral, ≤2/5 = Bear

---

**NOT financial advice. Educational use only.**
Inspired by Steve Van Metre's CTA Timer Pro methodology.
