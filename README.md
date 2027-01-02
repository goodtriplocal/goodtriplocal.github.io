# GOODTRIP — Local Travel Guide (Public Web)

Public travel guide website for the **GOODTRIP** YouTube Shorts (`@Goodtrip130`) & TikTok (`@goodtrip660`) channel.
Live at **https://goodtriplocal.github.io/** (GitHub Pages, `main` branch, root `/`).

## What's inside

- `calculator.html` — **Trip Budget Calculator**: pick one of 7 destinations (Japan Kyoto/Tokyo, Bali, Singapore, Bangkok, Seoul, Taipei, El Nido), 1–14 nights, 1–6 travelers, Budget / Mid-Range / Comfort, USD / EUR / GBP / JPY / KRW; live total + per-person + per-day, cost-bar breakdown (incl. Kyoto/Tokyo hotel tax, Bali levy, El Nido ETDF), budget-matched stay/spot/food/tour cards, copy-summary button and one clean Klook affiliate block. Built by `goodtrip-site-tools/build_calculator.py`.
- `index.html` — main guide hub: full-width hero with live search, **67 verified spots** (photo cards with FOOD / SPOT / RULE badges, one-word category chips All · Food · Spots · Hotels · Activities · Rules plus a Free / Budget toggle; empty categories show a Coming soon card with a Klook link), 2026 urgent-rules banner, saved list, currency converter, packing checklist, affiliate partner links, and the **Guides (18 SEO Articles)** tab.
- `posts/*.html` — 18 long-form SEO articles converted from `goodtrip-app/posts/*.md`, each with a real photo hero and a photo for every numbered section:
| Ep. 01 | Dec 26, 2026 | Japan | [Skip Ichiran! 3 Local Eats in Fukuoka Worth the Trip (2026 Guide)](posts/fukuoka-local-eats-guide-2026.html) |
| Ep. 02 | Dec 27, 2026 | Korea | [Skip Tourist Traps! 3 Free & Local Spots in Seoul (2026 Guide)](posts/seoul-free-local-spots-guide-2026.html) |
| Ep. 03 | Dec 27, 2026 | SE Asia | [Bangkok on $15: 3 Iconic Stops, Zero Tourist Scams (2026 Guide)](posts/bangkok-15-dollar-day-guide-2026.html) |
| Ep. 04 | Dec 27, 2026 | SE Asia | [Stop Reading Old Thailand Guides: 3 Entry Rules Changed (2026 Verified)](posts/thailand-entry-rules-2026.html) |
| Ep. 05 | Dec 28, 2026 | SE Asia | [1 Night in Taipei: 3 Night Markets Compared (2026 Hours, Prices & MRT Exits)](posts/taipei-night-markets-2026.html) |
| Ep. 06 | Dec 28, 2026 | Japan | [Japan Tax-Free Changed (Nov 2026): 3 Mistakes That Cost Your Refund](posts/japan-tax-free-2026.html) |
| Ep. 07 | Dec 29, 2026 | SE Asia | [El Nido Island Hopping 2026: Tour A vs B vs C (Real Pier Prices & Hidden Fees)](posts/el-nido-island-hopping-2026.html) |
| Ep. 08 | Dec 29, 2026 | Korea | [South Korea K-ETA 2027: Exemption Extended — 22 Countries Travel Free (Official Rules)](posts/korea-k-eta-2027.html) |
| Ep. 09 | Dec 30, 2026 | Japan | [7 Best Things to Do in Kyoto (2026): Real Prices, Hours & Best Times](posts/kyoto-7-best-things-2026.html) |
| Ep. 10 | Dec 30, 2026 | Japan | [Japan Hotel Tax Changed (2026–2027): Kyoto's 5 Tiers Now Live, Tokyo 3% From April 2027](posts/japan-hotel-tax-2026-2027.html) |
| Ep. 11 | Dec 31, 2026 | SE Asia | [5 Insane Views & Pools in Bali (2026): Real Prices, Hours & Best Times](posts/bali-5-views-pools-2026.html) |
| Ep. 12 | Jan 1, 2027 | SE Asia | [Singapore After Dark: 5 Insane Night Spots (3 Free, Up to S$39) — 2026 Show Times, Prices & Tips](posts/singapore-night-spots-2026.html) |
| Ep. 14 | Jan 2, 2027 | SE Asia | [5 Best Phuket & Krabi Day Trips Under $50 (2027 Real Prices)](posts/phuket-krabi-day-trips-2027.html) |
| Ep. 16 | Jan 2, 2027 | Japan | [5 Tokyo Hotels Under $100 Near Train Stations (2027 Real Prices)](posts/tokyo-budget-hotels-2027.html) |
| Ep. 17 | Jan 2, 2027 | SE Asia | [5 Iconic Bangkok Street Food Stops Under $5 (2027 Real Prices)](posts/bangkok-street-food-under-5-2027.html) |
| Pack 1 · Kyoto | Jan 2, 2027 | Japan | [5 Best Kyoto Hotels & Stays for 2027 (Real Prices): From $53 at Kyoto Station to a 4.9★ Ryokan](posts/kyoto-best-stays-2027.html) |
| Pack 1 · Seoul | Jan 2, 2027 | Korea | [Seoul in 2027: 2 Real-Photo Hotels, 2 Must-Eat Places & 2 Big Sights (Real Prices & Hours)](posts/seoul-hotels-food-activities-2027.html) |
| Pack 1 · Bali | Jan 2, 2027 | SE Asia | [Bali in 2027: 3 Real-Photo Resorts (From $123) & 2 Iconic Sights — Real Prices, Hours & Honest Catch](posts/bali-resorts-activities-2027.html) |
- `sitemap.xml`, `robots.txt`, `.nojekyll` — GitHub Pages & search-engine basics.
- `assets/` — favicon, apple-touch-icon and Open Graph image.
- `assets/spots/` — optimized real spot photos (16:10, <= 720 px wide, JPEG) used by the hub cards and guide sections.
- `assets/posts/` — guide hero photos (16:9, 960x540).
- `assets/hero-bg.jpg` — 2:1 hero background photo.

## Principles

- Clean, information-first layout — no clutter, no pop-ups.
- **Real photos only** — no AI-generated images. Every photo comes from the verified episode material (Wikimedia Commons CC0 / CC BY / CC BY-SA, Pexels, and the Ep.01 spot photos via Google Maps listings); credits are listed in each page footer.
- Real, verified places and figures checked against Google Maps, official sites and local listings (December 2026).
- **Affiliate disclosure** is shown wherever affiliate links appear (Klook via Travelpayouts: https://klook.tpx.lu/HrZ2tep4). All outbound affiliate links use `rel="noopener sponsored"`.
- Editorial note: the companion Pickle mini-app lives separately in `goodtrip-app/index.html` and is not part of this repo.

## Rebuilding

```bash
python3 goodtrip-site-tools/build_photos.py   # crop/compress the real photos -> goodtrip-site/assets/
python3 goodtrip-site-tools/build_site.py     # rebuild goodtrip-site/ (also runs build_photos)
python3 goodtrip-site-tools/verify_site.py    # check local links / image paths / alt text
```

Photos and their sources are mapped in `goodtrip-site-tools/build_photos.py` (`PHOTO_SPECS`);
spot-card photos/badges/tags are mapped in `SPOT_MEDIA` inside `goodtrip-site-tools/build_site.py`.

## Adding a new episode article

1. Add the Markdown file to `goodtrip-app/posts/` and add its metadata (hero, section photos, credits) to `POSTS` in `goodtrip-site-tools/build_site.py`.
2. Add photo specs to `PHOTO_SPECS` in `goodtrip-site-tools/build_photos.py` and spot media to `SPOT_MEDIA`.
3. Run `python3 goodtrip-site-tools/build_site.py` to regenerate `goodtrip-site/`.
4. Commit and push `goodtrip-site/` to this repository's `main` branch — GitHub Pages deploys automatically.

## Local preview

```bash
cd goodtrip-site && python3 -m http.server 8000
# open http://localhost:8000/
```

---
© 2026 GOODTRIP · [YouTube @Goodtrip130](https://www.youtube.com/@Goodtrip130) · [TikTok @goodtrip660](https://www.tiktok.com/@goodtrip660)
