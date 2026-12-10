# Ice My Pearls: website

A one-page, mobile-first site for Ice My Pearls (tooth gems & grills, Las Vegas).
Plain HTML/CSS/JS with no build step. Upload `index.html` + `assets/` to any static host (Netlify, Vercel, GitHub Pages, Squarespace code page…).

Preview locally: `python3 -m http.server` then open http://localhost:8000

## Filled in from their Instagram + Google listing
Address (9765 W Charleston Blvd, Las Vegas, NV 89117), phone, hours (Mon–Sat 11–7, Sun 2–7), deposit & 48-hr cancellation policy, 30-day gem guarantee, aftercare, grill metals, 13 gallery photos.

## Still placeholders (search `index.html` for `[`, shown with a dashed pink outline)
| Token | Where |
|---|---|
| `[PRICE]` | Service cards, multi-gem tiers, grill add-ons |
| `[TURNAROUND]` | Custom Grills card + grill FAQ |
| Booking widget | `#booking-embed`: commented Square / Acuity / Calendly snippets. The button currently opens their Instagram DMs, which is how they book now. |
| `[SITE_URL]` | `<head>` canonical/og:url + JSON-LD url. Also make `og:image` absolute. |
| Logo | Hero uses a coded version of their logo. For the real file, swap in `<img src="assets/logo.png">` (comment in the hero). |

## Adding photos
800px-wide WebP in `assets/gallery/`, copy a gallery `<button>`, set `data-kind="gem"` or `"grill"`, real `width`/`height` and `alt`.
