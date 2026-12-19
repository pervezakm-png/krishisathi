# KrishiSathi · কৃষিসাথী

An all-in-one farm app for Bangladesh, in English and Bangla, for farmers and agriculture students.
It is an installable web app (PWA): it opens in any browser, installs to the phone's home screen,
works offline, and can be packaged for the Google Play Store as a Trusted Web Activity.

## What is live and what is still sample data

| Part | Status |
|---|---|
| Weather (all 64 districts) | **Live** from [Open-Meteo](https://open-meteo.com/), refreshed every 30 min, saved for offline use |
| Farm advisor | Uses the live forecast (rain, fog, cold, heat) |
| Weather farm alerts | Live: rain, fog and heavy-dew nights, best spray days, storms, heat, cold nights |
| Crops | 14: rice, wheat, maize, potato, tomato, brinjal, chilli, onion, mustard, lentil, jute, cauliflower/cabbage, mango, banana (30 diseases and pests) |
| Disease check | Simulated result (needs a trained leaf-image model) |
| Market prices | Sample (next: daily prices from DAM) |
| Community Q&A, jobs | Sample, saved in the browser only (next: shared database) |
| Farm records | Saved in the browser only (next: user accounts + database) |

## Files

- `index.html` – the whole app (HTML, CSS, JS)
- `manifest.webmanifest` – app name, icons and colours for installing
- `sw.js` – service worker that keeps the app working offline
- `icons/` – app icons (normal and maskable for Android)

There is no build step. Serve the folder with any static host.

## Run locally

```bash
npx serve .        # or: python3 -m http.server 8080
```

Open http://localhost:3000 (or :8080). The service worker and install button need `localhost` or HTTPS.

## Weather data

`https://api.open-meteo.com/v1/forecast` is called straight from the phone for the selected
district town, with `timezone=Asia/Dhaka` and 7 forecast days. No API key is needed for
non-commercial use. If the app is later run commercially (ads, paid plans), Open-Meteo
requires a paid API plan. Attribution: weather data by Open-Meteo.com, CC BY 4.0.

"Use my location" picks the nearest district town from the phone's GPS.

## Road to the Play Store

1. Host this folder on HTTPS (GitHub Pages, Netlify, Cloudflare Pages or Firebase Hosting).
2. Package it with [Bubblewrap](https://github.com/GoogleChromeLabs/bubblewrap) or [PWABuilder](https://www.pwabuilder.com/)
   to get a signed `.aab`, and add the `/.well-known/assetlinks.json` file it gives you to the site.
3. Google Play developer account (25 USD one time), closed test with 12 testers for 14 days, then production review.

## Next steps

1. Backend (Firebase or Supabase): user accounts, shared Q&A posts, jobs, synced farm records.
2. Daily market prices from the Department of Agricultural Marketing (DAM).
3. Disease check with a real leaf-image model.
4. Full Bangla for advice and alert text.
