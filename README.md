# SnoozeQuest marketing site

One-page static site for [snoozequest.kartavyeah.com](https://snoozequest.kartavyeah.com/) — no build
step, no framework, no package manager.

> **Canonical home (moved 2026‑12‑26):** this repo *is* the website now
> (files at repo root). It was copied one‑time from the private
> `Coollarm-android` monorepo's `website/` folder so GitHub Pages can
> serve it on the free plan without exposing the app code. Edit the
> site here, not in the app repo.

```
website/
├── index.html          all markup, CSS, UI JS, and the Three.js hero module inline
├── robots.txt           allow all + sitemap pointer
├── sitemap.xml          single-URL sitemap (with OG image extension)
├── README.md
└── assets/
    ├── logo-dark.png        official neon bell+puzzle mark (nav, footer, fallback, JSON-LD logo)
    ├── header-dark.png      official neon "SnoozeQuest" lockup (early-access panel)
    ├── favicon.png          64×64, generated from logo-dark.png
    ├── apple-touch-icon.png 180×180 navy badge + neon mark
    ├── og.jpg               1200×630 Open Graph / Twitter card image
    └── game-*.jpg           7 game thumbnails (540×862, from design/shots-v3-*.png)
```

Total on disk: ~680 KB (`index.html` ≈ 100 KB, `assets/` ≈ 556 KB). Runtime
downloads from CDNs: Three.js 0.164.1 core + `RoomEnvironment`, GSAP 3.12.5 +
ScrollTrigger, and two Google Fonts families.

## Preview locally

ES modules + importmap need HTTP, not `file://`:

```bash
cd website
python3 -m http.server 8017 --bind 127.0.0.1
# open http://127.0.0.1:8017/
```

## Deploy

Any static host works (GitHub Pages, Cloudflare Pages, Netlify, S3). For
GitHub Pages, publish the **contents of `website/`** at the site root:

- **Dedicated repo / `gh-pages` branch (recommended):** copy `website/*` to the
  root of the `gh-pages` branch (or a `snoozequest-site` repo), then
  Settings → Pages → Deploy from branch → `gh-pages` / `/ (root)`.
  GitHub Pages' "deploy from branch" option only serves repo root or `/docs`, so
  either copy the folder to the branch root or use an Actions workflow:

  ```yaml
  # .github/workflows/pages.yml (in the repo hosting the site)
  name: Deploy website
  on:
    push:
      branches: [main]
      paths: ['website/**']
  permissions:
    contents: read
    pages: write
    id-token: write
  jobs:
    deploy:
      runs-on: ubuntu-latest
      environment:
        name: github-pages
        url: ${{ steps.deployment.outputs.page_url }}
      steps:
        - uses: actions/checkout@v4
        - uses: actions/configure-pages@v5
        - uses: actions/upload-pages-artifact@v3
          with:
            path: website
        - id: deployment
          uses: actions/deploy-pages@v4
  ```

- **Custom domain:** add `snoozequest.kartavyeah.com` under Settings → Pages → Custom
  domain (this creates a `CNAME` file in the published branch — add
  `website/CNAME` containing `snoozequest.kartavyeah.com` if you deploy via Actions), then
  enable "Enforce HTTPS".
- **Cloudflare Pages / Netlify:** build command: none; output/publish directory:
  `website`.

## Placeholders to replace before launch

The domain and inbox are placeholders. Search-and-replace when the real ones
exist:

| Placeholder | Where | Notes |
|---|---|---|
| `https://snoozequest.kartavyeah.com/` | `index.html` `<link rel="canonical">`, `og:url`, `twitter`/OG image URLs, JSON-LD `url`/`image`/`logo`/`publisher.url`; `robots.txt` `Sitemap`; `sitemap.xml` `<loc>` + `<image:loc>` | Canonical/OG URLs must be absolute and match the live host, or link previews break. |
| `hello@snoozequest.kartavyeah.com` | `index.html` waitlist script (`var to = ...`), footer "Say hello" and privacy note area | Used by the `mailto:` waitlist compose and footer link. |
| Store links | Early-access "Android / iOS · Coming soon" pills, hero pill, footer | Intentionally **not** links today — SnoozeQuest is pre-release. When store listings exist, turn each `.store-pill` into `<a href="…" rel="noopener">` and update the "Coming soon" copy (hero pill, section copy, footer). |
| Waitlist backend | `#waitlist` form in `index.html` | The form is a static `mailto:` draft, clearly labelled in the UI ("opens your mail app… no address is stored here"). To collect emails, point the form at a form service or serverless endpoint and update `.form-note` + `.form-status` handling. |
| OG image | `assets/og.jpg` | Regenerate after visual changes (see below). Keep 1200×630 JPEG, < 300 KB. |

Not invented anywhere on the page: store ratings, user counts, download
numbers, review quotes, launch dates. Copy says "Coming soon" and is derived
from the repo (offline-first alarm/games, seven games from `GameMeta.kt`,
earned snooze, on-device streaks, no account needed, account optional for
sync/leaderboards). JSON-LD `offers.price` is `0` per the brief — change if
pricing changes.

## How the hero works

- **Three.js 0.164.1** pinned via importmap from jsDelivr; `RoomEnvironment`
  PMREM for reflections, ACES Filmic tone mapping, `MeshPhysicalMaterial`
  clearcoat indigo enamel dome (lathed spline profile), brushed-steel canvas
  roughness maps, extruded amber puzzle piece, cyan rim light, warm key spot
  with PCF soft shadows, amber fill.
- **Scene extras, all procedural:** dawn skyline (extruded boxes with emissive
  canvas-texture windows, fog, rooftop crowns/masts, two blinking beacons),
  two star layers, additive sun + cool glow sprites, floating amber embers, a
  soft blob + shadow-catcher under the clock. No models or textures are
  downloaded.
- **Interaction:** mouse-move camera parallax; drag-to-rotate with inertia on
  the clock; clicking either bell (raycast in screen space) or the "Ring the
  bell" button / `R` key triggers the ring animation (hammer chatter, bell
  shake, shockwave rings, cyan ray pulse, puzzle spin + glow) and a synthesized
  WebAudio bell ding (two inharmonic strikes, no audio files). The amber puzzle
  also answers a click/tap.
- **Scroll choreography:** GSAP 3.12.5 + ScrollTrigger (jsDelivr) scrub the
  hero progress: camera dollies in, the clock rises and rotates, and the copy
  fades as the rounded `.sheet` slides over the fixed stage. A second scrub
  lights up the manifesto word by word. All of it is optional: if GSAP fails to
  load the page still works with the CSS/IntersectionObserver reveals.
- **Performance:** DPR capped at 1.75 desktop / 1.25 on the stacked mobile
  layout; shadow map 2048 / 1024; antialias on; fewer buildings, stars, embers
  and a lower city scale on mobile. The rAF loop pauses on
  `visibilitychange` and when the hero leaves the viewport
  (IntersectionObserver), which also hides the fixed stage.
- **Reduced motion:** `prefers-reduced-motion: reduce` renders a single static
  frame (no rAF loop, no GSAP tweens, no CSS motion); drag/keyboard rotation
  re-renders on demand; the ring button still plays the ding.
- **Fallbacks:** if WebGL fails (or context is lost) `html.no-webgl` shows a CSS
  gradient stage with the official neon logo PNG (`assets/logo-dark.png`). If
  the Three.js module never boots (CDN blocked), an 8-second watchdog shows the
  same fallback; all page content and the waitlist remain plain HTML/JS.

## Assets & provenance

| Asset | Source | Processing |
|---|---|---|
| `logo-dark.png`, `header-dark.png` | `app/src/main/res/drawable-nodpi/snoozequest_{logo,header}_dark.png` | copied as-is (official neon DarkMode art per `docs/DESIGN-VECTORS.md`) |
| `favicon.png`, `apple-touch-icon.png` | `logo-dark.png` | PIL: square-padded 64×64 PNG; 180×180 on `#16233D` navy badge |
| `game-*.jpg` | `design/shots-v3-{wordle,flappy,reflex,sudoku,geo,chains,guesser}.png` (1080×2400) | PIL: cropped to the game area (`y 296..2020`, removing status bar, white app bar and green "Done" footer), resized to 540×862, JPEG q82 progressive |
| `og.jpg` | rendered from this page's own hero (Three.js scene live) at 1200×630 | PNG → JPEG q86 progressive; captured at 1200×630 with the hero micro-list hidden and h1 at 80px so buttons keep bottom margin |

Regenerate thumbnails + icons:

```python
from PIL import Image
import shutil
A = 'website/assets'
shutil.copyfile('app/src/main/res/drawable-nodpi/snoozequest_logo_dark.png', f'{A}/logo-dark.png')
shutil.copyfile('app/src/main/res/drawable-nodpi/snoozequest_header_dark.png', f'{A}/header-dark.png')
for n in ['wordle','flappy','reflex','sudoku','geo','chains','guesser']:
    im = Image.open(f'design/shots-v3-{n}.png').convert('RGB').crop((0,296,1080,2020))
    im = im.resize((540, round(im.height*540/im.width)), Image.LANCZOS)
    im.save(f'{A}/game-{n}.jpg', quality=82, optimize=True, progressive=True)
```

Regenerate `og.jpg` (headless Chrome, software WebGL if no GPU):

```bash
# from repo root, with `python3 -m http.server 8017 --bind 127.0.0.1` running in website/
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
  --use-angle=swiftshader --enable-unsafe-swiftshader --hide-scrollbars \
  --window-size=1200,630 --virtual-time-budget=9000 \
  --screenshot=og-raw.png http://127.0.0.1:8017/
python3 -c "from PIL import Image; Image.open('og-raw.png').convert('RGB').save('website/assets/og.jpg', quality=86, optimize=True, progressive=True, subsampling=1)"
```

Tip: headless Chrome enforces a minimum window width of ~500 px, so use
`--window-size=1200,630` for OG and real device emulation (CDP) for mobile
screenshots. For the cleanest OG crop, hide `.hero-micro`/`.hero-foot` and keep
`.hero h1` ≤ 80 px (see git history of the capture command — or just check the
resulting image visually; buttons should sit ≥ 24 px above the bottom edge).

## Verify

```bash
cd website && python3 -m http.server 8017 --bind 127.0.0.1 &
for p in / /robots.txt /sitemap.xml /assets/logo-dark.png /assets/header-dark.png \
         /assets/og.jpg /assets/game-wordle.jpg /assets/favicon.png; do
  curl -s -o /dev/null -w "%{http_code} $p\n" "http://127.0.0.1:8017$p"
done
xmllint --noout website/sitemap.xml

# quick desktop hero screenshot
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
  --use-angle=swiftshader --enable-unsafe-swiftshader --hide-scrollbars \
  --window-size=1280,800 --virtual-time-budget=9000 \
  --screenshot=/tmp/sq-desktop.png http://127.0.0.1:8017/
```

Checked in this batch (headless Chrome + SwiftShader, CDP device emulation):

- 1280×800, 1440×900, 1024×768, 1920×1080 and a tall 1000×1400 window (desktop layout)
- 390×844 @2x phone viewport (hero fits the viewport incl. both CTAs, micro list and hint; no horizontal overflow), 768×1024 tablet, 360×740 small phone
- every section on desktop and mobile: marquee, how-it-works, 7 game cards, why-it-works, manifesto (scroll word-scrub), early-access panel, footer
- mid-scroll hero (fixed stage dolly + clock rise/rotate + sheet overlap)
- ring state via "Ring the bell" (hammer, shockwaves, ray pulse, puzzle spin)
- `prefers-reduced-motion: reduce` (single static render, full text visible)
- WebGL disabled (`html.no-webgl` fallback on desktop + mobile)
- JSON-LD parses, one `<h1>`, single canonical, OG/Twitter tags present

## Known gaps / follow-ups

- Final domain, inbox, store URLs and a real waitlist backend are placeholders (see table above).
- The OG/Twitter image URL is absolute against `https://snoozequest.kartavyeah.com/`; update it if the preview host changes.
- Screenshots in `assets/game-*.jpg` come from `design/shots-v3-*.png` (practice-mode captures that include the in-game top strip and "Practice round — no alarm." footer; the thumbnail crop hides most of the footer with a bottom gradient). Replace with store-ready captures when available.
- The `mailto:` waitlist depends on the visitor having a mail client configured; the status line gives the address plus a subject fallback.
- Fonts (Google Fonts: Bricolage Grotesque, Geist) and Three.js/GSAP (jsDelivr) are loaded from public CDNs; self-host them if you need a zero-third-party-request page. The footer privacy note discloses both CDNs.
