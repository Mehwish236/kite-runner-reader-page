# 🪁 The Kite Runner — Reader Landing Page

A UI/UX concept project: a book landing/review page designed around
*The Kite Runner* by Khaled Hosseini — built as a design exercise rooted in
a book I genuinely love, rather than a generic template.

## Why this project

I wanted a portfolio piece that wasn't just "another landing page" — every
color, illustration, and layout choice here ties back to the book itself:
a parchment background for its literary feel, an indigo dusk tone for
Kabul's kite-flying evenings, and a hand-illustrated kite (with a trailing
string that threads down the page) as the page's signature visual element.

## Features

- **Custom hero section** with an original SVG kite illustration and a
  string motif connecting it to the section below
- **Synopsis section** — original summary and quick facts (setting,
  timeframe, narration, core themes)
- **Theme tags** — guilt & redemption, friendship, fathers & sons, class &
  ethnicity, immigration, and more
- **Reader reflections** — three original, hand-written reader notes
  (not quotes from the book itself — see disclaimer below)
- **Interactive rating breakdown** — overall score plus a bar-chart style
  breakdown (story, emotional impact, writing style, pacing)
- **Working "Add to my reading list" button** — toggles state with JS
- **Fully responsive** — reflows cleanly down to mobile
- **Accessible** — visible focus states, `prefers-reduced-motion` support

## Tech stack

| Layer     | Tech |
|-----------|------|
| Structure | HTML5 |
| Styling   | CSS3 (custom design system: color variables, CSS Grid, fluid type with `clamp()`) |
| Graphics  | Hand-coded inline SVG (kite illustration + thread divider) |
| Behavior  | Vanilla JavaScript (button state toggle) |
| Type      | Fraunces (display serif), Source Serif 4 (body), Inter (UI labels) |

## Project structure

```
kite-runner-page/
├── index.html      # Self-contained page (HTML + CSS + JS in one file)
└── README.md
```

## Running it locally

No build step needed — it's a single static HTML file.

1. Download/clone the repository
2. Open `index.html` directly in your browser, or use VS Code's Live
   Server extension for auto-reload while editing

## Important note on content

This is a **fan-made, non-commercial reader page** built purely as a UI/UX
design exercise — it is **not affiliated with Khaled Hosseini or the
book's publisher**. The synopsis, themes, and "reader notes" are all
**original writing**, not quotes from the novel — no text from the book
itself is reproduced anywhere on this page.

## Possible next steps

- Add a light/sepia reading-mode toggle
- Connect the "Add to reading list" button to real local storage or a
  backend
- Turn this into a small series — one landing page per favorite book

## Author

Built by Mehwish Mazari as a UI/UX design and frontend development
portfolio project.
