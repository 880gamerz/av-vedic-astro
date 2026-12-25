# AV Vedic Astro v4 — Private Family Edition + All-India Online City Search

## Key Upgrades in v4
1. **100% Blank Start (Zero Hardcoded DOB / Personal Data):** Safe to share with anyone — every user enters their own details and data stays strictly in their own device's `localStorage`.
2. **All-India Online City / Town / Village Search:** Search literally any city, town, district, or village in India online (via free OpenStreetMap Nominatim + Photon fallback, plus 75+ offline Indian cities fallback) — auto-fills exact Latitude & Longitude for Kundli, Kundli Milan, and Top Live Sunrise/Sunset/Rahu Kaal!
3. **Private Family Access Passcode Lock:** Built-in SHA-256 Passcode Gate blocks unauthorized visitors.
   - **Default Family Passcode:** `108108`
   - To change the passcode: unlock app → tap the 🔒 icon in the header → generate your new SHA-256 hash → paste into `PASSCODE_SHA256` in `index.html`.
   - To disable the lock: set `PASSCODE_ENABLED = false` in `index.html`.
4. **How to Host from a PRIVATE GitHub Repo for FREE:**
   - Free GitHub Pages requires a Public repo, **OR** you can make your GitHub repo **Private** and deploy it for ₹0 on **Cloudflare Pages** (`pages.cloudflare.com`) or **Netlify** (`app.netlify.com`) — both connect directly to Private GitHub repos for free!
