# Motion preview source

Builds `preview/motion/index.html` (served at https://sayedamr-dev.github.io/mrsmoothie/preview/motion/).

    cd preview/motion-src
    python3 build.py

Standard library only. Reads `menu.json` (sibling) and the `LOGO_B64` constant inside `build.py`.
Writes `../motion/index.html`. The live site (`/index.html`) and `/admin.html` are not built from here.

## Deploying a change

1. Run `python3 build.py`.
2. Replace `preview/motion/index.html` (GitHub web editor: open the file, select all, paste the built HTML, commit to `main`).
3. GitHub Pages rebuilds in 40-90 s. Check the live URL and compare the served byte length with the local file.

## What is in the page

- `menu.json` -> sections and items; the grid is generated at build time, so the HTML is self-contained (no fetch).
- Card art is drawn in CSS per item (glass + liquid in the item's `c1`/`c2` colours, plus steam / ice / bubbles / citrus / leaf by the section's `art` type).
- Motion budget: an IntersectionObserver gives `.live` to at most 6 on-screen cards (`MAXLIVE` in the script). Only `.card.live` elements run their looping CSS animation, and only `transform` / `opacity` are animated.
- `prefers-reduced-motion` switches the motion layer off.

## Status (Dec 29, 2026)

Photos are not wired in yet. 79 card images (420x420 webp, ~18 KB each) are prepared as `img/card-*.webp` in the working copy but only `p-belila-59.webp` reached the repo: GitHub's web uploader would not finish a bulk binary commit.
