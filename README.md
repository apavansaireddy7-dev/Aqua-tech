# 💧 AquaDetect AI — Next-Gen Water Analysis & Pollution Detection Platform

**The new version** of water quality monitoring & pollution detection.

A modern, self-contained, AI-powered web application that analyzes water quality,
detects pollution, and provides actionable insights — all in a beautiful,
responsive dashboard. No build step required — just open `index.html`.

---

## ✨ Features

- 📊 **Real-Time Dashboard** — Water Quality Index (WQI) gauge, active alerts,
  and 8 live parameter cards (pH, turbidity, TDS, dissolved O₂, temperature,
  conductivity, nitrate, phosphate).
- 🧪 **Water Analysis** — Enter any location and 8 water parameters to get an
  instant AI assessment with a WQI score, pollution grade, detected
  contaminants, and corrective recommendations.
- 🔬 **Pollution Detection** — AI engine flags out-of-range parameters, ranks
  their severity, and suggests treatment actions.
- 📈 **Live Monitoring** — Animated real-time charts for DO, temperature,
  turbidity, and pollution index with pause/resume control.
- 🗺️ **Pollution Map** — Visual hotspot map with color-coded markers
  (safe / moderate / critical) and heat zones.
- 💧 **Water Bodies** — Searchable & filterable table of monitored locations.
- 📄 **Reports & CSV Export** — Historical readings with one-click CSV download.
- 🌙 **Dark / Light theme** toggle.
- 📱 **Fully responsive** — mobile-friendly layout.
- ✨ Smooth animations, glassmorphism design, and modern UI.

## 🚀 Getting Started

This is a **static site** — no dependencies or build tools needed.

### Option A: Open directly
Double-click `index.html` to open it in your browser.

### Option B: Run a local server (recommended)
```bash
cd aquadetect-ai
# Python
python -m http.server 8080
# then visit http://localhost:8080
```

### Option C: Live demo command
```bash
start index.html
```

## 🧠 How the AI engine works

1. **Water Quality Index (WQI)** — Each of the 8 parameters is scored against
   its safety range (e.g. pH 6.5–8.5). A weighted average produces a 0–100 index.
2. **Pollution Risk** — Derived from the WQI (Low / Medium / High with a % risk).
3. **Contaminant Detection** — Out-of-range parameters are flagged and classified
   by severity (Slight / Elevated / Severe).
4. **Recommendations** — Specific treatment actions are generated per contaminant.

## 🗂️ Project Structure

```
aquadetect-ai/
├── index.html      # Main page structure
├── css/
│   └── style.css   # Modern glassmorphism styling + animations
├── js/
│   └── app.js      # All logic (data, charts, AI analysis, filtering, export)
├── vercel.json     # Vercel deployment config
└── README.md
```

## 🌐 Deployment

You can deploy this to **Vercel** with zero configuration:

```bash
vercel
```

Or push to a GitHub repo and import it into Vercel — it will auto-detect the
static site.

---

Built with care for cleaner, safer water. 💙
