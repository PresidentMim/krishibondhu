# 🌱 কৃষিবন্ধু · KrishiBondhu

**AI-powered crop price prediction & direct market linkage for small farmers in Bangladesh**

> ন্যায্য দামের তথ্য, সঠিক সময়ে, কৃষকের নিজের ভাষায় — গ্রামীণ আয় বাড়ানোর সবচেয়ে সস্তা উপায়।
> *Fair price information, at the right time, in the farmer's own language.*

**Adaptics – Open Innovation Hackathon · Round 2 Prototype**
Shortlisted from 700+ Round 1 submissions.

| | |
|---|---|
| **Participant** | Mahfuzur Rahman Mim (solo) |
| **University** | University of Liberal Arts Bangladesh (ULAB) — BSc in Computer Science & Engineering, final year |
| **Email** | mahfuzur.rahman2.cse@ulab.edu.bd |
| **LinkedIn** | linkedin.com/in/miminld |
| **Domains** | Agricultural Supply Chain Management + AI in Rural Development & Economic Empowerment |

---

## The Problem

Small farmers in Bangladesh sell crops at low farm-gate prices because they don't know the fair market price, the best week to sell, or who to sell to directly. Middlemen capture most of the margin, and post-harvest price crashes push many farmers into debt. About **45% of Bangladesh's workforce** works in agriculture, mostly small and marginal farmers. Existing price apps only show today's price, assume English + smartphones + bank payments, and don't connect a farmer to a nearby buyer.

## The Solution

KrishiBondhu is a **Bangla-first** mobile/web app that:

1. **Predicts the fair crop price for the next 2–4 weeks** and shows the **best week to sell** — with a confidence range, never a single misleading price.
2. **Connects farmers directly** to nearby verified wholesale buyers, cold-storage owners and cooperatives — transparent offered prices, village collection, cash on collection.
3. Works for **low-literacy, low-connectivity users**: Bangla voice input, and **SMS alerts** on any basic phone.

Target: **+10–15% farm-gate income per harvest**, starting in 3 pilot districts, scaling to all 64 districts.

## Features in This Prototype

- 🌾 **Crop selector** — 6 crops: ধান (rice), আলু (potato), পেঁয়াজ (onion), টমেটো (tomato), মরিচ (chilli), বেগুন (brinjal)
- 📍 **District selector** — 8 districts: ঢাকা, রংপুর, রাজশাহী, খুলনা, কুমিল্লা, বগুড়া, ময়মনসিংহ, বরিশাল
- 📈 **4-week price forecast** — deterministic demo model (crop base price × district multiplier × seasonality × trend × seeded variation) rendered as an inline SVG chart with a **confidence band**, today's price, **best week to sell**, expected gain % vs selling today, and a week-by-week table
- 🤝 **Verified buyer matching** — 5 buyers per district (wholesale, cold storage, cooperative, processor/exporter) with offered price per maund, distance, rating, completed deals, and call/SMS actions (demo)
- 🧮 **Cost-vs-income calculator** — seed, fertilizer, labour, transport vs quantity × price → profit and return on cost; auto-synced with the forecast
- 📱 **SMS alert demo** — example Bangla SMS messages in a phone mockup (price today, forecast, buyer offer, weather warning)
- 🎙️ **Bangla voice input** — Web Speech API (`bn-BD`) where supported, e.g. say “আলু, রংপুর”; graceful fallback otherwise
- 🇧🇩 **Bangla-first UI** with English subtitles, Bangla numerals, mobile-responsive, green agricultural theme

## Tech

- **Single self-contained `index.html`** — inline CSS + vanilla JavaScript, **zero external dependencies / no CDN**, works offline and on GitHub Pages as-is
- Inline **SVG chart** drawn by JS (no chart library)
- Deterministic seeded model so the same crop + district + date always gives the same forecast (stable for evaluation)
- Production roadmap (from Round 1 PPT): Python + scikit-learn (Random Forest / Gradient Boosting) price forecasting, FastAPI, PostgreSQL, React Bangla UI, SMS gateway, official market-price data (Department of Agricultural Marketing) + weather APIs

## How to Run

No build step, no install:

```bash
# Option 1 — just open the file
open index.html            # macOS
xdg-open index.html        # Linux

# Option 2 — serve locally (recommended)
python3 -m http.server 8000
# then visit http://localhost:8000
```

Or deploy free on **GitHub Pages**: push this folder to a repo → Settings → Pages → deploy from branch → done.

## Demo Data Disclaimer

> **Demo prototype with sample market data for hackathon evaluation.**
> Prices, forecasts and buyer listings in this prototype are **sample data, not live market prices**. No SMS is actually sent. The production version will use official wholesale price data, weather data, and a verified buyer network with ratings and cooperative mediation.

## Roadmap

1. Collect 3 years of district crop prices; train the forecast model (10 most-traded crops first)
2. Bangla app + buyer directory for 3 pilot districts; pilot with 100 farmers for one harvest season and measure income change
3. SMS mode + district expansion
4. Future: crop-disease advice from photos, micro-loan linkage from predicted income, cold-storage booking, export-price signals

## References

- Bangladesh Bureau of Statistics — agriculture employment share (~45%)
- Department of Agricultural Marketing, Bangladesh — wholesale price data
- FAO — smallholder market access reports
- BCG Data Science Job Simulation (Forage, 2026) — ML modelling experience applied here

---

*Thank you for considering KrishiBondhu. — Mahfuzur Rahman Mim*
