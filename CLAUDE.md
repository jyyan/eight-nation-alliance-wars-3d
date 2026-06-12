# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A side-by-side comparison of two AI-built implementations of the same brief: a single-file, interactive 3D visualization (Three.js) of the 1900 Eight-Nation Alliance campaign (大沽口 → 天津 → 北京), presented like a TV history special with a timeline, free camera, faction flags, and battle effects. UI text is Traditional Chinese (zh-Hant).

- `fable5/` — built by Claude Fable 5
- `opus4.8/` — built by Claude Opus 4.8

Each directory contains:
- `index.html` — the complete, self-contained app (HTML + CSS + JS in one file; no build step)
- `README.md` — the saved Claude Code session transcript, including the **original prompt at the top**, which is the de facto spec for the project

## Running and validating

There is no build system, package.json, linter, or test suite.

- **Run:** open `fable5/index.html` or `opus4.8/index.html` directly in a modern browser. Internet access is required on first load (Three.js and Google Fonts come from CDNs).
- **Syntax check** (the method used during development): extract the `<script>` body from the HTML into a temp `.mjs`/`.js` file and run it through `node --check` (or `new Function`/parser via `node -e`). Write temp files inside the project directory — paths like `D:\tmp` may not exist.

## Architecture (both implementations)

Both are single-file Three.js apps with the same internal layering, top to bottom inside `index.html`:

1. **CSS shell** — broadcast-style overlay UI (lower-thirds, vignette/scanlines, timeline bar, force panels) defined with CSS variables for faction colors.
2. **Historical data layer** — plain JS constants: `NATIONS` (eight nations with troop strengths + entry dates + sourcing notes), Qing/Boxer forces, `GENERALS` (with strict first-appearance dates), place coordinates `P`, river/railway control-point arrays, battle `PHASES`, `UNITS` with keyframe tracks `[t, x, z, hp, visible]`, and an `EVENTS` script array driving captions, camera moves (`cam`), and effects (`fx`).
3. **3D scene** — procedural terrain (height function for the North China plain/Bohai coast), rivers/railway as ribbon geometry along curves, cities/forts, ships, canvas-painted flag textures per nation.
4. **Engine** — timeline playback that interpolates unit keyframes, fires events, tweens the camera, and renders effects (artillery, machine guns, naval bombardment, weather, Boxer charges).

Key technical difference between the two:
- `fable5/index.html` — Three.js **0.128 UMD** via jsdelivr `<script src>`; hand-rolled orbit camera (drag/wheel/right-click pan/double-click focus); was authored in sequential chunks using `/*__C2__*/`-style placeholder markers.
- `opus4.8/index.html` — Three.js **0.160 ES modules** via unpkg import map; uses `OrbitControls` and `CSS2DRenderer` addons.

## Domain constraints (from the spec in the READMEs)

These are hard requirements from the original prompt — preserve them in any edit:

- **Dual-layer faction identification:** Alliance units are blue with per-nation flags (JP/RU/GB/FR/US/DE/IT/AT, each recognizably drawn); Qing regulars are yellow; Boxers are red.
- **Historical sequencing:** generals may only appear from their correct first-appearance date. In particular, Waldersee must NOT appear before the fall of Beijing (he arrived after); early phases are commanded by Seymour, Gaselee, and national detachment commanders. Every general's label shows their debut date/battle.
- **Troop strength figures must carry sourcing/estimate notes** and reflect real disparities (Japan and Russia largest contingents; ~20,000 in the August march on Beijing).
- Everything stays in **one HTML file** per implementation.
