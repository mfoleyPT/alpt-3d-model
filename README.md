# Active Life PT — 4303 Ebenezer Rd — 3D Space Model (practice build)

A single-file Three.js scene showing a block-level 3D model of the proposed
flagship layout: reception, turf lane, Active Strength floor, studio, Styku
room, staff desk, break room, locker rooms, and the recovery lounge.

This is a **schematic**, not a construction drawing — dimensions are
approximate and meant for visualizing the layout, not for permits or bids.

## What it is
- One file: `index.html`
- No build step, no npm install, no framework
- Uses Three.js loaded straight from a CDN (unpkg) via an import map
- Drag to rotate, scroll to zoom, right-click-drag to pan

## Step 1 — Try it locally (2 minutes)
Browsers block ES module imports over `file://`, so you need a tiny local
server — this is normal, not a bug.

**If you have Python installed (most Macs do):**
```
cd path/to/this/folder
python3 -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

**If you have Node instead:**
```
npx serve .
```

## Step 2 — Put it on GitHub
1. Go to github.com → New repository → name it something like `alpt-3d-model`
2. Upload `index.html` (and this README) — GitHub's web UI lets you drag
   files straight in, no git command line needed
3. Commit

## Step 3 — Turn on GitHub Pages (this is the "free hosting" part)
1. In your new repo: **Settings → Pages**
2. Under "Build and deployment," set **Source: Deploy from a branch**
3. Branch: `main`, folder: `/ (root)` → Save
4. Wait ~1 minute, then GitHub gives you a live URL like:
   `https://yourusername.github.io/alpt-3d-model/`

That URL is now a shareable, live 3D model — you can send it to Joe or
Christina without them installing anything.

## How to edit the layout
Everything lives in the `<script type="module">` block near the bottom of
`index.html`, under the section marked:
```
FLOOR PLAN LAYOUT (approximate — adjust to real dimensions)
```
Each zone is one `makeZone({...})` call with:
- `x`, `z` — position of the zone's front-left corner, in feet
- `w`, `d` — width and depth, in feet
- `color` — hex color
- `label` — text that floats above the zone
- `wallHeight` — set above 0 to give it visible walls (rooms) vs. 0 (open floor)

Coordinate system: `x` runs left→right across the 90' width, `z` runs
front→back (0 = glass storefront on Ebenezer Rd, 90 = back wall).

To move a room, just change its `x`/`z`/`w`/`d` numbers and refresh.

## Natural next steps once you're comfortable
- Swap the block placeholders for real GLTF equipment models (free ones
  exist on Sketchfab/Poly Haven) once you want it to look less "programmer art"
- Pull real dimensions off the J.C. BAR lease PDF and update the numbers
- If you want true photoreal (not code-based) renders, that's a different
  tool — see the Claude Design prompts already in the project dashboard,
  or SketchUp Free + Veras for a from-scratch modeled approach.
