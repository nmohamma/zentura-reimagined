# Zentura Reimagined — Unofficial Concept Redesign

A concept redesign of [zentura.agency](https://www.zentura.agency/), built as a demonstration project for the Senior Creative Developer role at Zentura Agency.

**Unofficial concept.** Not affiliated with, endorsed by, or commissioned by Zentura. Their projects are credited in the work section; all covers are original / generative placeholders, no Zentura assets were copied.

Live demo: `[https://zentura-reimagined.vercel.app](https://zentura-reimagined.vercel.app)` 

## What it is

A single-page, scroll-driven agency site in the Stripe / Notion / Ramp / Relume / Aside / ElevenLabs register — clean, premium, and quiet in its motion, not loud.

- **Hero** — kinetic type: “Design. Motion. Engineering.” over a mouse/touch-reactive dot-grid canvas, magnetic buttons, custom cursor, count-up stats
- **Act 01 — Pinned scroll story** — Design → Motion → Engineering. The mockup morphs as you scroll: wireframe → easing curve → code / performance targets. Uses GSAP ScrollTrigger. Unpins and stacks on mobile.
- **Act 02 — Horizontal work gallery** — Zentura’s 6 real projects: Renewably UK, Freelance Skills Africa, Ultra Chef, Orbit Logistics, Lumen Health, Common Ground. Each opens a case-study dialog.
- **Act 03 — Motion Lab** — working experiments, not just a showreel:
  - Easing playground (4 curves + duration control)
  - Draggable card stack
  - Micro-interactions, live reduced-motion toggle, copy-email
  - Reusable component / tilt demo
- **Principles, craft checklist, and application CTA** — pre-addressed to `official@zentura.agency`

## Tech

- Plain HTML / CSS / JavaScript in a single `index.html` — no build step, no framework needed to run it
- GSAP + ScrollTrigger (CDN) for scroll storytelling and the horizontal gallery
- Canvas for the hero dot-grid
- System + manual `prefers-reduced-motion` support, keyboard-accessible dialogs and controls, semantic HTML

> The blueprint for this demo specified Next.js + TypeScript + GSAP + Framer Motion. This deployable version is the same design and motion system compiled to a single static file so it can be hosted free on Vercel with no build. The motion tokens, easing system, and component structure are documented in the blueprint.

## Run locally

```bash
# any static server works, e.g.
npx serve .
# or
python3 -m http.server 8000
```

Then open http://localhost:8000

## Deploy to Vercel (free, no domain needed)

1. Create a GitHub repo, e.g. `zentura-reimagined`, and upload `index.html`, `README.md`, and `vercel.json` to it.
2. Go to [vercel.com/new](https://vercel.com/new) → **Import Git Repository** → pick `zentura-reimagined`.
3. Framework Preset: **Other**. Build Command: leave empty. Output Directory: leave empty.
4. Click **Deploy**. You get `https://zentura-reimagined.vercel.app` (or a similar free subdomain).
5. Optional: in Vercel → Settings → Domains, rename the project to `zentura-reimagined` if it isn't already.

Every push to `main` redeploys automatically.

## Files

- `index.html` — the whole site, self-contained
- `vercel.json` — static config for Vercel
- `README.md` — this file

## Credits

- Concept, design, and motion: Orimpo
- Zentura projects credited in the Work section belong to Zentura Agency and their clients.
