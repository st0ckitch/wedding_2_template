# Giorgi & Anna — Wedding Invitation

A cinematic, single-page wedding invitation for **Giorgi & Anna** — 30 September 2026,
Mtskheta, Georgia, *where two rivers meet*.

“Amber & Obsidian” art direction: a dark, editorial, film-still aesthetic with a warm
candlelit palette, real golden-hour photography of the Greater Caucasus, and the Georgian
**MCh Ma Si Vardi Serif** typeface setting the couple's names in both Latin and Georgian.

## Features

- **Cinematic hero** — full-bleed Caucasus landscape, Ken-Burns push-in, drifting ember
  particle field (canvas), mouse-parallax depth, and a curtain-reveal intro.
- **Light / dark mode** — a warm "day" theme and the default "night" theme, with the three
  full-bleed photo bands (hero, countdown, interlude) kept cinematic-dark in both. Remembers
  your choice and respects `prefers-color-scheme`.
- **Live countdown** to the ceremony, with an "add to calendar" (.ics) download.
- **Our Story** timeline with scroll-reveal and image parallax.
- **RSVP form** (saves to `localStorage`, shows a thank-you state).
- **Gallery** with a hover-zoom lightbox, plus "coming after the wedding" placeholders and a
  wedding-film tile.
- Accessible: respects `prefers-reduced-motion`, graceful `<noscript>` fallback, no broken
  image boxes.

## Viewing it

- **Live (GitHub Pages):** enable Pages on the `main` branch (root) and visit
  `https://<user>.github.io/<repo>/`.
- **Locally:** open [`index.html`](index.html) at the repo root — a fully self-contained
  single file (fonts + all images embedded as base64). It works by double-click, over email,
  or on any static host, even offline. Because nothing is loaded over a separate path, the
  images can never fail to appear.
- **Editing:** work in [`site/index.html`](site/index.html) (the multi-file source), then
  regenerate the root file with the embed step (see below).

## Structure

```
index.html              # self-contained site — served by GitHub Pages, opens anywhere
site/
  index.html            # editable multi-file source
  assets/fonts/         # MCh Ma Si Vardi Serif (.otf)
  assets/img/           # 14 photographs
  CREDITS.md            # photo & type attribution
```

### Regenerating the self-contained root file after editing `site/`

```bash
python3 - <<'PY'
import re, base64
html=open('site/index.html',encoding='utf-8').read()
for p in sorted(set(re.findall(r"assets/(?:fonts|img)/[\w.\-]+", html))):
    ext=p.rsplit('.',1)[-1].lower()
    mime={'otf':'font/otf','jpg':'image/jpeg','png':'image/png'}[ext]
    html=html.replace(p, f"data:{mime};base64,"+base64.b64encode(open('site/'+p,'rb').read()).decode())
open('index.html','w',encoding='utf-8').write(html)
PY
```

## Credits

Photography from Unsplash (free to use); typeface supplied by the couple.
Full attribution in [`site/CREDITS.md`](site/CREDITS.md).
