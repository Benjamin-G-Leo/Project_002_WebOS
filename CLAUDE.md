# CLAUDE.md

Project_002_WebOS — the owner's first HTML project: a Spider-Man themed "web OS" dashboard ("SPIDER-NET // OS_V4.2") in a single file, `OS.html`. It is a learning project, so explain changes in beginner-friendly terms.

## Run

```bash
open OS.html   # no build step, no dependencies to install
```

Needs an internet connection: Tailwind (`cdn.tailwindcss.com`), Google Fonts (Orbitron, Share Tech Mono) and the background image all load remotely.

## Layout

A Tailwind bento grid (`md:grid-cols-3`) of glassmorphism cards (`.cyber-glass`):

1. **Web-Shooter Telemetry** (2 columns) — fluid and pressure sliders plus an OVERDRIVE toggle that adds `.overdrive-active` (pulsing red) to `#web-shooter-card`.
2. **Spidey-Sense Radar** — animated `<canvas id="radarCanvas">` with a sweep beam; random threat blips appear, and clicking the radar adds one. Threat % drives the SECURE / TINGLING / DANGER badge.
3. **Spider-Bot Network** — three bots whose signal bars drift every 3 s.
4. **Terminal Feed** (2 columns) — clock plus a scrolling log (`log(message, colorClass)`, capped at 50 lines) that the other widgets write to.

The footer keeps the original "Who is Spider-Man?" Wikipedia link.

## Code conventions

- Everything stays in `OS.html`: inline `<style>` for custom CSS (glass, sliders, overdrive animation, scrollbar), Tailwind classes for layout, one inline `<script>` at the end of `<body>`.
- The script is split into commented sections (Helpers, Clock, Telemetry, Radar, Spider-Bot Network, Boot sequence). `$` is a shortcut for `document.getElementById`. Add new widgets as a new section.
- The background image is hot-linked from wallpapers-clan.com; if it stops loading, save a copy into the repo and reference it locally.
- `.DS_Store` is gitignored.
