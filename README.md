# Offline Studio — deploy notes (GitHub Pages, $0)

Files in this folder (upload all three, same directory):

- `index.html` — the whole storefront (single file, zero external dependencies): **9 apps + Solo Founder Toolset bundle**, category filter pills (`All`, `Work & Dev`, `Money & Career`, `Life & Home`), LIVE / Launching Soon badges, JSON-LD `ItemList` with all 19 Gumroad offers
- `sitemap.xml` — one URL: `https://mycms2007.github.io/offline-studio/` (lastmod 2026-12-23)
- `robots.txt` — allows crawling + points at the sitemap

## Deploy steps (about 5 minutes, after the user approves)

1. On GitHub (`@mycms2007`), create a **public** repository named `offline-studio` (no README needed).
2. Upload `index.html`, `sitemap.xml`, `robots.txt` to the repository root (`Add file → Upload files`, then Commit).
3. Repository → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
4. Wait ~1–2 minutes, then open `https://mycms2007.github.io/offline-studio/` on phone and desktop.
5. Go to **Google Search Console** → Add property → URL prefix `https://mycms2007.github.io/offline-studio/` → verify (HTML tag or DNS/GitHub org verification) → **Sitemaps** → submit `sitemap.xml`.
6. Optional: once the URL is live, add `og:image` (1280×630) pointing at a hosted screenshot such as `https://mycms2007.github.io/offline-studio/og-image.png`.

## Launch toggle — `STUDIO_CONFIG` (one line per product)

In `index.html`, near the bottom inside `<script>` (starts around line 1072):

```js
const STUDIO_CONFIG = {
  products: {
    "ai-spend-guard": { live: true },
    "solobill":       { live: true },
    "clientbrief":    { live: true, liteLive: false },   // Pro LIVE · Lite queued
    "jobtrack":       { live: true },
    "subzero":        { live: true },
    "movekit":        { live: false },                   // queued
    "readshelf":      { live: false },                   // queued
    "habitpulse":     { live: false },                   // queued
    "mealprepos":     { live: false }                    // queued
  },
  bundle: { live: true }
};
```

- `live: true` → card shows the **LIVE** pill and its real Gumroad Pro ($) + Lite (free) buttons.
- `live: false` → card shows **LAUNCHING SOON** + a dashed locked box (grid border also goes dashed).
- `liteLive: false` → Pro is live but the free Lite edition is still queued (only ClientBrief today; remove the line once `clientbrief-lite` is published).
- `bundle.live` → switches the bundle band's `Get the bundle — $22` button on/off.

**On 2026-12-23 after 19:53 KST**, when the 9 queued Gumroad listings are published: flip `movekit`, `readshelf`, `habitpulse`, `mealprepos` to `live: true`, remove `liteLive: false` from `clientbrief`, re-upload `index.html`.

Tip: also update the JSON-LD at the top of `index.html` — change the queued products' `"availability": "PreOrder"` to `"InStock"` (search for `PreOrder` — 9 occurrences: ClientBrief Lite + 4 queued apps × 2 offers).

## Updating prices / links

All displayed prices, links and copy live inline in the nine `<article class="card">` blocks, the bundle band, and the JSON-LD block at the top of `index.html`. Search for `gumroad.com/l/` to find every outbound link, or `data-product=` to find each card.

## Category filter pills

Each card carries `data-cat="work-dev|money-career|life-home"`. The pills at the top of `#products` filter cards client-side (no URL change). Counts in the pills are static text (`9 / 3 / 2 / 4`) — update them if you add or move a product.
