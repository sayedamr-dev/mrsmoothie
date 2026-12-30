# Motion preview source

Builds `preview/motion/index.html` (served at https://sayedamr-dev.github.io/mrsmoothie/preview/motion/).

    cd preview/motion-src
    python3 build.py

Standard library only. Reads:

- `../../menu.json` — the one menu file for the whole repo (the site and the owner panel read the same file). There is no longer a copy next to this script.
- `LOGO_B64` inside `build.py` — the logo.
- `../motion/img/*.webp` — the card photos, inlined as data URIs at build time.
- `../motion/media/hero.mp4` and `hero.jpg` — the home page video and its poster. These are referenced by path, not inlined, so they stay separate downloads.

Writes `../motion/index.html`. The live root site (`/index.html`) and `/admin.html` are not built from here.

## What the page does at runtime

- The built page is self-contained, but on load it fetches `../../menu.json` and rebuilds the menu from it. So a price change, a new item or a new photo from the owner panel shows on the site within about a minute without a rebuild. If that fetch fails, the menu baked in at build time is what you see.
- The category bar (`#catbar`) is built from the `CAT` map in `build.py`: the owner's own names for the sections (القهوة، مشروب ساخن، عصائر فريش، سموذي، ميلك شيك، رز بلبن، بليلة، الحلو، كنزات). `fruit-salad` and `waffle` are merged into one `الحلو` section on the page; in `menu.json` they stay two groups so the owner panel can still edit them apart.
- An item with no price (`p: []`) shows "السعر قريبًا" on its card and cannot be added to the cart: the item sheet says the price is not set yet and the add button is disabled.
- Pressing "ابعت الطلب على واتساب" posts the order to the Apps Script backend before WhatsApp opens, so it lands in the owner panel.
- The hero video is `preload="none"` with a poster; it starts playing when it is on screen, and it does not autoplay when the phone reports save-data, a 2G connection, or prefers-reduced-motion.

## Owner side

- `/owner.html` — the owner panel (التعديل / الأوردرات / الإيراد / الصاريف). Same password as `/admin.html`.
- Backend: the Apps Script web app (see `BACKEND` in both pages). It commits `menu.json`, `uploads/*` photos and `data/YYYY-MM.json` (orders + expenses) through the GitHub API with the key stored in its script properties.
- Orders and expenses live in `data/YYYY-MM.json`, one file per month.

## Deploying a change

1. Run `python3 build.py`.
2. Commit `preview/motion/index.html` to `main`. GitHub's web uploader renames a file it has already staged in the same session ("index (2).html"), so upload under a temporary name, then rename it to `index.html` in the editor.
3. GitHub Pages rebuilds in about a minute. Check the live URL and compare the served byte length with the local file.

## What is in the page

- Card art is drawn in CSS per item (glass + liquid in the item's `c1`/`c2` colours, plus steam / ice / bubbles / citrus / leaf by the section's `art` type).
- Motion budget: an IntersectionObserver gives `.live` to at most 6 on-screen cards (`MAXLIVE` in the script). Only `.card.live` elements run their looping CSS animation, and only `transform` / `opacity` are animated.
- `prefers-reduced-motion` switches the motion layer off.

## Status (Dec 30, 2026)

- 87 items in 10 page sections (79 from the printed menu + 8 cans).
- The كنزات (cans) section has no prices yet; the owner is to send them.
- The home page video is in place (802 KB, 960x540, muted, loops).
