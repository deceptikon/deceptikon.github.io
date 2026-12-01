# deceptikon.ru — CV (EN + RU)

Hand-written HTML, no build step, no frameworks, no webfonts. Two pages share one stylesheet.

```
.
├── index.html          # English CV  →  https://deceptikon.ru/
├── ru/index.html       # Russian CV  →  https://deceptikon.ru/ru/
├── assets/cv.css       # screen + @media print (A4) styles, single file
└── .nojekyll           # serve files as-is, skip Jekyll processing
```

## Deploy

GitHub Pages serves this repo at deceptikon.ru (CNAME + `main` / root).

## The soft highlights

Anything wrapped in `<span class="todo soft">…</span>` is a *sane guess* that is
still worth double-checking: a pale tint on screen, invisible in the PDF.
Find them all:

```bash
grep -o 'todo soft">[^<]*' index.html ru/index.html
```

Typical items to verify: Tamga start date, salon/staff/booking metrics,
Kyrgyz Railways VM counts and security details, freelance 2023 line,
English/Kyrgyz language levels.

## PDF export

Open the page → **Ctrl/Cmd + P** → *Save as PDF*, **A4**, margins **Default**,
scale **100%**, **Background graphics off**. Target: 2 pages, nothing cut mid-block.
`assets/cv.css` handles it (`@page` + a `@media print` block): toolbar and buttons are
hidden, links lose their underline/blue, dates keep their column.

Optional — generate headlessly (needs Chrome/Chromium once):

```bash
CHROME=/path/to/chrome   # or the binary from `npx -y puppeteer browsers install chrome`
"$CHROME" --headless=new --disable-gpu --no-pdf-header-footer \
  --print-to-pdf=cv-en.pdf "file://$PWD/index.html"
"$CHROME" --headless=new --disable-gpu --no-pdf-header-footer \
  --print-to-pdf=cv-ru.pdf "file://$PWD/ru/index.html"
```

## Editing notes

- Layout is **single column on purpose** — ATS parsers and LinkedIn import read it
  correctly; sidebars turn into word soup.
- Structure is semantic: `<header>` → `<section id="…">` → `<article class="job">`,
  skills in a `<dl>`. Style hooks: `.job-head`, `.dates`, `.place`, `.summary`, `.earlier`.
- Keep the two languages structurally identical (same `id`s, same bullet order) so
  diffs stay readable.
- Print font stack covers Cyrillic on Windows/macOS/Linux (Charter → Cambria →
  PT Serif → Georgia → DejaVu Serif). Don't add a Latin-only webfont.
