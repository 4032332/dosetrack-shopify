# DoseTrack Organiser — Shopify theme

The storefront for [dosetrack.neurotrocity.com](https://dosetrack.neurotrocity.com). A
single-product theme built around a live WebGL model of the organiser rather than
product photography.

## Connecting

Shopify admin → **Online Store → Themes → Import → Connect from GitHub**, then pick
`4032332/dosetrack-shopify` and the `main` branch. Shopify syncs both ways after that:
edits made in the theme editor are committed back here.

## Structure

| Path | Contents |
|---|---|
| `sections/dosetrack-organiser.liquid` | The whole product page — hero, week, mechanism, app, buy widget, specs |
| `assets/dosetrack-three.js` | three.js, flattened from an ES module into a classic script |
| `assets/dosetrack-hdr.js` | The studio HDRI, base64-encoded (Shopify rejects `.hdr` assets) |
| `assets/dosetrack-scene.js` | The WebGL stage — geometry traced from the product photography |
| `assets/dosetrack-page.js` | Scroll choreography, colourway switching, cart wiring |
| `assets/dosetrack.css` | Page styles |
| `templates/` | `index` and `product` both render the organiser page; the rest are plain fallbacks |

## Regenerating

The theme is **generated**, not hand-edited. Source lives in the `dosetrack` project
alongside the standalone page:

```bash
cd ../dosetrack/mockup && python3 build-theme.py
```

That splits `template.html` into the Liquid section, CSS and JS assets, downsizes the
product stills to WebP, and rewrites the buy widget to post to the real cart. Edit
`template.html` / `scene.js` and re-run — don't edit the generated files here, they
will be overwritten.

## The buy widget

The page offers a colour and a pack tier; the live product is ten flat variants. The
section emits a SKU→variant map from Liquid and `dosetrack-page.js` rebuilds the SKU
from the current selection:

- one → `DT-ORG-1-{BLU|PUR|ORG}`
- two → `DT-ORG-2-{BB|BP|BO|PP|PO|OO}` (a second colour picker appears)
- three → `DT-ORG-3-SET`

Prices and availability come from Shopify, so the page can't drift from the product.
