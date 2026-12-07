# Bailey Esoteric Astrology & Numerology

A calm, guided web app built on Alice Bailey's *Esoteric Astrology* (A Treatise on the Seven Rays, Vol. 3) and *The Labours of Hercules*, paired with companion **Pythagorean (1–9)** and **Chaldean (1–8 · planetary rulers & compound numbers)** numerology tools.

## Features

- **Guided Multi-Screen Flow:** Opens on a welcoming home screen with separate, focused views for **Natal Chart**, **Esoteric Reading**, **Pythagorean Numerology**, **Chaldean Numerology**, and **Signs & Rays Reference** — each opening with a plain-English introduction for newcomers.
- **Plain-English Personal Interpretation:** Every reading opens with a jargon-free **"What This Means for You"** takeaway highlighting natural strengths, habits & blind spots to watch for, what to strive for, and 3 practical everyday practices (plus plain-English summaries on both Numerology screens and inside each Core Three sign card).
- **Worldwide Birth City Search:** 145+ built-in offline cities (with US 2-letter state abbreviation support like `Sioux City, IA` or `Sioux City, Iowa`), a touch-friendly custom dropdown for iPhone/mobile, and automatic online worldwide geocoding via Open-Meteo.
- **Mobile & iPhone Friendly:** Explicit light/dark theme variables (Parchment Light / Celestial Dark), touch-optimized buttons, and a helpful notice if opened in an email viewer that disables JavaScript.
- **Private & Self-Contained:** Single-file `index.html` with zero build step. All chart calculations and numerology readings run locally in the browser.

## Use

Open `index.html` in any modern browser (Safari, Chrome, Edge, Firefox), or publish via GitHub Pages (Settings → Pages → deploy from the `main` branch) for a live mobile-friendly link.

## Notes

- Calculated positions use approximate JPL orbital elements (1800–2050, typically within ~1°). Placements near a sign boundary are flagged so they can be checked against a printed chart.
- Numerology readings work best when entering a user's **full birth name** (Pythagorean) or **most commonly used name** (Chaldean).
