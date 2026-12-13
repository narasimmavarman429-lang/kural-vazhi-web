# குரல் வழி — Kural Vazhi (Web)

**உங்கள் குரலே வழிகாட்டி** — a Tamil voice tour guide for Tamil Nadu.

Kural Vazhi lets anyone explore Tamil Nadu's famous tourist places **by speaking
Tamil**. Say a place name — *"மதுரை"*, *"ஊட்டி பற்றி சொல்லு"* — and the guide
speaks back the details in Tamil: what the place is, when to go, and how to reach it.
It is built for Tamil speakers who find reading English hard, and for elders and
first-time travellers who would rather listen than read.

This web version grows out of the **Kural Vazhi** Android app built for the
Scaler × Wispr Flow "India Runs on Voice" hackathon.

## Features

- **Voice search in Tamil** — tap *பேசித் தேடு* and speak a place name
  (Web Speech API, `ta-IN`). Common Tamil spellings and spoken variants are matched.
- **Tamil voice replies** — place details are read aloud in Tamil
  (`speechSynthesis`, Tamil voice when available), with *மீண்டும் கேளுங்கள்* (replay)
  and *நிறுத்து* (stop) controls.
- **Type-to-search** — works in Tamil or English (`மதுரை`, `Ooty`, `big temple`…).
- **10 Tamil Nadu places** — Madurai Meenakshi Temple, Rameswaram, Thanjavur
  Brihadeeswarar Temple, Kanchipuram, Ooty, Kanyakumari, Mamallapuram, Srirangam,
  Narthamalai, Hogenakkal Falls. Each has a Tamil description, district, best time
  to visit, and how to reach (nearest station / airport).
- **Graceful fallbacks** — if the browser has no voice recognition, the site says
  so in Tamil and typing still works fully.
- **Live map** — a Leaflet + OpenStreetMap map of Tamil Nadu with a marker for
  every place. Tap a marker (or a card) to open that place's details with Tamil
  voice. If the map CDN cannot load, the map hides itself and the rest of the
  site keeps working.
- **"Near you" live location** — tap *📍 என் இருப்பிடம் — அருகில் உள்ள இடங்கள்*
  and the site finds your location, then lists all 10 places sorted by distance
  (nearest first, distance in km on every card), drops a 📍 marker for you on the
  map, and speaks the nearest place in Tamil: *"உங்களுக்கு மிக அருகில் உள்ள இடம்
  X, Y கிலோமீட்டர் தூரத்தில் உள்ளது"*. If location permission is denied, a friendly
  Tamil message appears and manual browsing continues as normal.
- **Directions** — every place has a *🧭 வழி காட்டு* button that opens Google Maps
  directions to its exact coordinates.
- **Mobile-friendly**, dark premium theme with big, readable Tamil text.

## How to run

No build step, no dependencies to install — it is one self-contained `index.html`.

- **Locally:** open `index.html` in a browser. For voice search, use **Chrome**
  (desktop or Android) and allow microphone access. Note: some browsers only allow
  the microphone on `https://` or `localhost` pages — if voice search does not start
  from a local file, serve the folder, e.g. `python3 -m http.server` and open
  `http://localhost:8000`.
- **Online (GitHub Pages):** push this folder to a GitHub repo → *Settings → Pages →
  Deploy from branch* → the site goes live at `https://<username>.github.io/<repo>/`.

## Tech used

- HTML5 + CSS3 (inline, no framework) + vanilla JavaScript
- Web Speech API — `SpeechRecognition` (`ta-IN`) for Tamil voice input,
  `speechSynthesis` for Tamil voice output
- Leaflet 1.9 (CDN) + OpenStreetMap tiles for the map
- Geolocation API (`navigator.geolocation`) + Haversine distance calculation
- Google Maps directions links (per-place coordinates)
- Google Fonts: Noto Sans Tamil + Inter (optional; falls back to system fonts offline)

> **Note:** voice search and live location both need a secure context —
> `https://` (GitHub Pages) or `http://localhost`. They will not start from a
> plain `file://` page in most browsers.

## Built by

**Narasimma Varman** — BA Tourism & Travel Management, H.H. Rajah's College, Pudukkottai.
Rack It Up Hackathon 2026 (solo entry).
