# GOODTRIP — Local Travel Guide (Public Web)

Public travel guide website for the **GOODTRIP** YouTube Shorts (`@Goodtrip130`) & TikTok (`@goodtrip660`) channel.
Live at **https://goodtriplocal.github.io/** (GitHub Pages, `main` branch, root `/`).

## What's inside

- `index.html` — main guide hub: 13 verified spots (filter by region / category), saved list, currency converter, packing checklist, affiliate partner links, and the **Guides (5 SEO Articles)** tab.
- `posts/*.html` — 5 long-form SEO articles converted from `goodtrip-app/posts/*.md`:
| Ep. 01 | Dec 26, 2026 | Japan | [Skip Ichiran! 3 Local Eats in Fukuoka Worth the Trip (2026 Guide)](posts/fukuoka-local-eats-guide-2026.html) |
| Ep. 02 | Dec 27, 2026 | Korea | [Skip Tourist Traps! 3 Free & Local Spots in Seoul (2026 Guide)](posts/seoul-free-local-spots-guide-2026.html) |
| Ep. 03 | Dec 27, 2026 | SE Asia | [Bangkok on $15: 3 Iconic Stops, Zero Tourist Scams (2026 Guide)](posts/bangkok-15-dollar-day-guide-2026.html) |
| Ep. 04 | Dec 27, 2026 | SE Asia | [Stop Reading Old Thailand Guides: 3 Entry Rules Changed (2026 Verified)](posts/thailand-entry-rules-2026.html) |
| Ep. 05 | Dec 28, 2026 | SE Asia | [1 Night in Taipei: 3 Night Markets Compared (2026 Hours, Prices & MRT Exits)](posts/taipei-night-markets-2026.html) |
| Ep. 06 | Dec 28, 2026 | Japan | [Japan Tax-Free Changed (Nov 2026): 3 Mistakes That Cost Your Refund](posts/japan-tax-free-2026.html) |
- `sitemap.xml`, `robots.txt`, `.nojekyll` — GitHub Pages & search-engine basics.
- `assets/` — favicon, apple-touch-icon and Open Graph image.

## Principles

- Clean, information-first layout — no clutter, no pop-ups.
- Real, verified places and figures checked against Google Maps, official sites and local listings (December 2026).
- **Affiliate disclosure** is shown wherever affiliate links appear (Klook via Travelpayouts: https://klook.tpx.lu/HrZ2tep4). All outbound affiliate links use `rel="noopener sponsored"`.
- Editorial note: the companion Pickle mini-app lives separately in `goodtrip-app/index.html` and is not part of this repo.

## Adding a new episode article

1. Add the Markdown file to `goodtrip-app/posts/` (same workspace) and add its metadata to `POSTS` in `goodtrip-site-tools/build_site.py`.
2. Run `python3 goodtrip-site-tools/build_site.py` to regenerate `goodtrip-site/`.
3. Commit and push `goodtrip-site/` to this repository's `main` branch — GitHub Pages deploys automatically.

## Local preview

```bash
cd goodtrip-site && python3 -m http.server 8000
# open http://localhost:8000/
```

---
© 2026 GOODTRIP · [YouTube @Goodtrip130](https://www.youtube.com/@Goodtrip130) · [TikTok @goodtrip660](https://www.tiktok.com/@goodtrip660)
