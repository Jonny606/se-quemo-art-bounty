# ¡SE QUEMÓ! — card game art entry

Design entry for bounty **TSK-K8MHRNFT** (card game art): one design system for the cards, the tin, the logo and a realistic mockup.

**Showcase page (GitHub Pages):** https://jonny606.github.io/se-quemo-art-bounty/

**Print files (ZIP, 300 dpi, 3 mm bleed):** https://se-quemo-assets-8ls05q-preview.freebuff.site/download/se-quemo-art-bounty.zip

## What is inside the ZIP

- `final_png/` — 11 print pieces (strawberry ingredient with the number 3, cat, chef, chocolate cake dessert, card back, tin lid, four tin sides, tin base) as PNG at final size, 300 dpi, 3 mm bleed every side.
- `H_mockup_closed_tin_and_cards.png` — realistic mockup of the closed tin with cards.
- `logo/` — `se-quemo_logo.svg` (vector, outlined letters) and a transparent 3000 px PNG.
- `docs/design_statement.txt`, `docs/notes.txt` — design statement and production notes (tools, fonts, licences, "I accept section 8").
- `guides/`, `source/` — print-guide sheet and editable build files, fonts and web page.

## How this Pages site is built

The workflow in `.github/workflows/pages.yml` downloads the final art bundle (the same ZIP), unpacks its `source/web` folder (page, images, fonts) into the Pages artifact and copies the ZIP to `/download/`. The site is static HTML; no login, no scripts.
