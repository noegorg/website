---
name: Noemi Grigoletto
description: Warm, soft and rounded design for an Italian dietitian nutritionist's website.
colors:
  background: "#f2eadf"
  ink: "#3b2a1e"
  text: "#5a3e2b"
  accent: "#7a5536"
  camel: "#b48a64"
  peach: "#efdccb"
  cream: "#faefd8"
  beige: "#ede2d2"
typography:
  display:
    fontFamily: "Playfair Display Variable, Georgia, serif"
  body:
    fontFamily: "Open Sans Variable, Open Sans, Arial, sans-serif"
rounded:
  card: "2.25rem"
  pill: "999px"
---

## Overview

The restyle (December 2026) follows Andrea's test design "Noemi Nuovo Design", adapted with the content of the live site. It is soft, warm and rounded: veiled cards with a white border, pill buttons, a morphing portrait and gentle drifting blobs on the homepage only.

## Colors

- Page background is beige `#f2eadf`; text is dark brown `#3b2a1e` with `#5a3e2b` for body copy; accent brown `#7a5536`; camel `#b48a64` for small lines and the dashed ring.
- Two muted tints add variety without contrast: peach `#efdccb` and cream-yellow `#faefd8` (taken from the wall of the portrait). Inner-page cards default to beige `#ede2d2`.
- Peach is used for the training section, the reviews, the footer on the homepage and selected cards. Cream is used for selected cards.
- Green, blue and pink are not used. Pink and peach blobs appear only behind the homepage hero.

## Typography

Playfair Display (variable, with italic) for headings; the italic accent word is in accent brown. Open Sans for body text and interface. The "Educazione alimentare" feature panels keep Open Sans bold headings, as on the previous site.

## Layout

Shared shell with fluid gutters and a 80rem maximum width. Inner pages have an eyebrow, a large title and veiled cards. Reviews are white cards in a horizontal scroll list.

## Components

- Primary action: dark brown pill with an arrow. Secondary: veil pill with a dark border. "Contattami" always has an envelope icon and is clearly a button (dark in the header).
- The contact band is a dark rounded panel with two light pills.
- Expandable rows (`details`) show a dark circle with "+" that rotates when open, so people see they open.
- Home service cards are fully clickable, with a photo, a title and a "Scopri" pill.
- Review cards: white, name, yellow stars, a 150-character excerpt and an "Altro…" disclosure.

## Do's and Don'ts

- Keep keyboard focus visible and respect reduced motion preferences (all animations are disabled).
- Keep contrast low and colors muted; do not add saturated colors.
- Keep the site static and mostly JavaScript-free: accordions use native `details`.
- Do not invent claims. The "500+ pazienti soddisfatti" badge uses the wording requested by Andrea.
- The original mark (`noemi-mark.png`, 322 px) is shown at 56 px in the header and footer; a larger original is needed for larger uses.

## Architecture

- Fully static Astro site with Tailwind CSS 4 through the Vite plugin. Global tokens and rules are in `src/styles/global.css`; inner-page rules are in `src/styles/service-pages.css`; the homepage has scoped styles.
- Shared data is typed in `src/data/`. Metadata is in `src/layouts/BaseLayout.astro`.
- Accessibility: semantic landmarks, skip link, visible focus, native mobile menu, alternative text.

## Delivery boundaries

- GitHub Pages hosts the static output at `noemigrigoletto.com`. AWS infrastructure is outside ordinary website work and live infrastructure must never be mutated.
