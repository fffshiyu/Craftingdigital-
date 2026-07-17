# Croissant page + dropdown page-switcher — Design

Date: 2026-07-16
File touched: `index.html` (single standalone file)

## Goal
Add a second scene ("croissant") to the FoFo site and turn the top-right theme
button into a dropdown page-switcher. Keep the existing pink editorial hero as
the first page. The old dark-minimalist theme retires from the menu.

## 1. Page architecture
- New attribute `data-page` on `<html>`: `"fofo"` (default) | `"croissant"`.
- CSS toggles `.fofo-page` vs `.croissant-page` blocks off `data-page`,
  mirroring the existing `pink-only` / `dark-only` pattern.
- The pink editorial hero = the **fofo** page, pinned to `data-theme="pink"`.
- Dark-minimalist markup stays in the file but is unreachable (removed from menu).

## 2. Top-right dropdown (replaces theme button)
- Pill trigger shows the current page's inline-SVG icon (flower / croissant).
  **No emoji** — inline SVG only (design-system rule).
- Menu has two rows, each icon + label:
  - flower → "fofocode"  → `data-page="fofo"`
  - croissant → "croissant" → `data-page="croissant"`
- Selecting a row sets `data-page`, updates the trigger icon, closes the menu.
- Click-outside closes the menu.

## 3. Croissant page (black theme)
- `牛角包.mp4` as full-bleed background video (`object-fit: cover`, black bg).
- Left black→transparent scrim gradient for text legibility.
- Left column: Balgin kicker → huge **CROISSANT** display heading →
  slogan **"Flaky. Buttery. Alive."** → small EN/CN subline → `order now →` CTA.
- Nav (food-related, black/transparent): logo `fofo bakery`;
  links **the menu · fresh daily · origin · visit**; dropdown at top-right.

## 4. Gesture box — bottom-right, reversed mapping
- The existing draggable cam window repositions to bottom-right on the croissant
  page (bottom-left stays for fofo) and drives the croissant video.
- Active-video selection keys off `data-page`.
- Mapping (opposite of fofo page): `currentTime = smoothed * duration`
  - fist (smoothed→0) → first frame = closed croissant
  - open hand (smoothed→1) → last frame = burst croissant
  - middle hand states scrub the middle
- Labels: `CLOSED / OPENING / BURST` (+ percent).
- Croissant video loaded as in-memory blob (like the other reels) so scrubbing
  works where the host lacks HTTP Range support (Cloudflare Pages).

## Out of scope
- `海洋垃圾.mp4` (ocean-trash) — untouched this round.

## Constraints honored
- No emoji anywhere (inline SVG icons).
- Local Balgin / Rahovets fonts for display type.
- Fofo page background stays pink `#FECCD1` (must match `fofo_pink.mov`).
