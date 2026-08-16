# Assessing Sustainable Smart Inks

**CASPA Science Fair 2026 — Ashley Xie**

Evaluating ink-base hydro-resistance and chemical stability for application in
eco-friendly and smart technologies.

## Live online

- **Deck** — https://squashxie.github.io/caspa-2026-smart-inks/
- **Report** — https://squashxie.github.io/caspa-2026-smart-inks/report.html

## What's here

| File | What it is |
| --- | --- |
| `index.html` | The presentation deck. 18 slides, built for a 16:9 display. |
| `report.html` | The same study as a scrolling write-up — better on a phone. |

Both are single self-contained files. No build step, no dependencies, no network
requests — they work opened straight from disk or served from GitHub Pages.

## Running the deck

Open `index.html` and press **F** for fullscreen.

| Key | Action |
| --- | --- |
| `→` `Space` `Enter` | Next slide |
| `←` | Previous slide |
| `Home` / `End` | First / last slide |
| `F` | Toggle fullscreen |
| `A` | Resume auto-advance immediately |

The deck starts in **auto-advance** and loops. Touching any control hands you
manual command; after 20 seconds of no input it resumes the loop on its own. So
it runs the booth unattended, and gets out of the way the moment you start
presenting.

## Publishing to GitHub Pages

From this folder:

```bash
git init -b main && git add . && git commit -m "CASPA 2026 science fair deck"
```

Create an empty repository on GitHub, then:

```bash
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git && git push -u origin main
```

Then in the repository: **Settings → Pages → Source: Deploy from a branch →
`main` / `(root)` → Save**. The site goes live at
`https://YOUR-USERNAME.github.io/YOUR-REPO/` within a minute or two.

## Notes on the data

- Smear percentages are Thermal 80%, Standard gel 35%, Oil-based 5%, Permanent 0%.
- **Graphite was recorded qualitatively.** It showed the flattest residual pattern
  of any medium but was never assigned a percentage, so it appears as a hatched
  bar labelled "Minimal" rather than a solid value. Slide 11 says so explicitly.
- The **two-axes scatter** (slide 12) maps the recorded observations onto a
  qualitative grid. Those are not measured coordinates, and the slide states that.

## Design

One idea carried through every element: ink meeting water. A curl-noise fluid
simulation runs live on a canvas behind the slides and blooms on each transition;
every gradient runs from ink-black into the hydro-teal accent; the specimen
graphics grow their bleed plumes in proportion to measured smear.

Typography is set in system stacks — a transitional serif for display, a humanist
sans for body, a monospace for data and labels — so nothing depends on a font CDN
that could fail on venue wifi.

The deck honours `prefers-reduced-motion`: the fluid simulation is disabled and
all transitions collapse.
