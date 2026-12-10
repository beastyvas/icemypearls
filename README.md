# Ice My Pearls: website

A one-page, mobile-first site for Ice My Pearls (tooth gems & grills, Las Vegas).
Plain HTML/CSS/JS with no build step. Upload `index.html` + `assets/` to any static host (Netlify, Vercel, GitHub Pages, Squarespace code page…).

Preview locally: `python3 -m http.server` then open http://localhost:8000

## Placeholders to replace before launch
Search `index.html` for `[`. On the page, every placeholder has a **dashed pink outline** so nothing ships by mistake.

| Token | Where |
|---|---|
| Logo (`.logo` block) | Hero: swap for `<img src="assets/logo.png" …>` (comment shows the exact tag) |
| `[PRICE]` | Service cards, multi-gem tiers, grill add-ons, removal (FAQ) |
| `[DURATION]`, `[15–30]` | Single Gem card, How It Works step 3 |
| `[METAL OPTIONS…]`, `[TURNAROUND]` | Custom Grills card + grill FAQ |
| `[e.g. genuine Swarovski…]` | Materials line under services |
| `assets/gallery/photo-1..10.svg` | Gallery: replace with real close-ups (WebP/JPG, ~800px wide), update `width`/`height`, `alt`, and `data-kind="gem"` or `"grill"` |
| `[DEPOSIT]`, `[24h]` | Booking deposit policy |
| Booking widget + `[BOOKING_URL]` | `#booking-embed`: commented Square / Acuity / Calendly snippets inside |
| `[6–24 months]`, `[30 min]` | FAQ answers |
| `[ADDRESS]`, `[HOURS]` | Footer |
| `[SITE_URL]`, `[OG_IMAGE_URL]` | `<head>` canonical + social preview (1200×630 JPG) |
| `[PHONE]`, `[STREET_ADDRESS]`, `[ZIP]`, `[OPENS]`, `[CLOSES]` | LocalBusiness JSON-LD in `<head>` |

Once the placeholders are filled in, also update the FAQPage JSON-LD in `<head>` to match.
