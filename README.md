# areeshakhan25.github.io

Personal portfolio for **Areesha Khan** — software engineer, full-stack · applied ML · automation.

**Live:** <https://areeshakhan25.github.io/>

---

## What this is

A hand-built static site. No framework, no build step, no page builder — which felt like the
honest choice for a portfolio that argues for writing things from scratch.

- **Three pages** — home, [all projects](https://areeshakhan25.github.io/projects/),
  [full work history](https://areeshakhan25.github.io/experience/), plus a custom 404.
- **One dependency** — `particles.js`, vendored locally. Everything else is vanilla:
  the typewriter, the scroll reveals, the scrollspy, the project filtering and the mobile nav
  are all plain JavaScript in a single 250-line file.
- **Project data is data** — `projects.json` and `skills.json` drive the cards and the skill
  grid, so adding a project means editing JSON, not HTML.
- **Project thumbnails are real screenshots** of the deployed applications, not mockups.

## Stack

| | |
|---|---|
| Markup | Hand-written HTML5 |
| Styling | Hand-written CSS3 — custom properties, grid, `clamp()` fluid type |
| Behaviour | Vanilla ES5-compatible JavaScript, `IntersectionObserver` |
| Type | Instrument Serif · IBM Plex Sans · IBM Plex Mono |
| Icons | Inline SVG sprite · [skillicons.dev](https://skillicons.dev) for stack logos |
| Hosting | GitHub Pages |

## Accessibility & performance notes

- Respects `prefers-reduced-motion` — animations, the typewriter and the particle field all
  switch off rather than degrade.
- Keyboard-navigable with visible focus rings; the mobile nav reports `aria-expanded`.
- Images carry intrinsic `width`/`height` and lazy-load below the fold, so there is no
  layout shift.
- No analytics, no trackers, no cookies, no contact form collecting anything.

## Structure

```
.
├── index.html              # home
├── 404.html                # self-contained (served from arbitrary paths)
├── skills.json             # skill grid data
├── assets/
│   ├── css/style.css
│   ├── js/script.js        # all behaviour
│   ├── js/app.js           # particles config
│   ├── js/particles.min.js # vendored
│   └── images/
└── projects/
    ├── index.html          # all projects + category filters
    └── projects.json       # project data
```

## Running locally

Any static server will do:

```bash
python3 -m http.server 8000
# or
npx serve .
```

Then open <http://localhost:8000>.

## Credits

Layout and section structure were adapted from the open-source
[Portfolio-Website](https://github.com/jigar-sable/Portfolio-Website) template by
Jigar Sable; the visual design, copy, data model and JavaScript in this repository were
rewritten from scratch.

---

<sub>© Areesha Khan. Find me on
[LinkedIn](https://www.linkedin.com/in/areeshakhan12/) ·
[GitHub](https://github.com/AreeshaKhan25).</sub>
