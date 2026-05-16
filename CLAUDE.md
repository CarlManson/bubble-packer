# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running locally

Single static HTML file — no build step, no dependencies.

```sh
python3 -m http.server 8000
# or
npx serve .
```

Open `http://localhost:8000`. No framework, no bundler, no package.json.

## Architecture

Everything lives in `index.html`: inline CSS, inline JS, a single `<canvas>` element.

**Core data structures**

- `bubbles[]` — array of `{id, x, y, r, color, bonds: Set<id>}` representing placed bubbles
- `growing` — a single in-progress bubble being grown by the current pointer hold; same shape as a bubble entry plus `startTs` and `rafId`
- `pendingTap` — `{id, t}` used to distinguish a quick tap (split) from a hold (grow)

**Interaction model**

- *Hold on empty space* → `startGrowing()` → `growFrame()` RAF loop expands `growing.r` at `GROW_SPEED px/s`; snaps to bond distance when it touches an existing bubble
- *Release* → `stopGrowing(true)` commits `growing` into `bubbles[]`, then calls `propagate()`
- *Tap on existing bubble* → `splitBubble(id)` replaces it with two equal children, each `r / √2`, bonded to each other and inheriting the parent's bonds

**Bond system**

Bubbles don't just touch — they overlap by `BOND_DEPTH * min(r1, r2)`. The "wall" is the chord at the intersection. `bondDist(r1, r2)` computes the centre-to-centre distance for this overlap. `propagate()` runs up to 80 spring-relaxation iterations after any structural change to push all bonded pairs to their target distance.

**Rendering**

Canvas rendering clips each bubble with `evenodd` to hide the portion covered by bonded neighbours (so the flat chord wall is visible). Walls are drawn on top as stroked lines between the two chord intersection points from `chordPoints()`.

**SVG export**

`buildSVG()` recomputes everything from scratch on demand. `svgBubblePath()` walks the chord-intersection points around a bubble's circumference, emitting arc segments for visible portions and skipping hidden ones. Isolated bubbles use two semicircle arcs (SVG arc can't self-close in one command).

**Key constants** (all at top of `<script>`): `GROW_SPEED`, `MAX_R`, `BOND_DEPTH`, `PALETTE`, `TAP_MS`.
