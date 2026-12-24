<div align="center">

# SPIDER-NET // WebOS

**A Spider-Verse "operating system" dashboard in a single HTML file.<br>My first HTML project.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-no_framework-F7DF1E?logo=javascript&logoColor=black)
[![License: MIT](https://img.shields.io/badge/License-MIT-22A06B)](LICENSE)

[**Widgets**](#widgets) · [**Run it**](#run-it) · [**How it's built**](#how-its-built)

<img src="docs/screenshots/dashboard.jpg" width="820" alt="The SPIDER-NET dashboard: telemetry, radar, Spider-Bot network and terminal feed">

</div>

---

## Widgets

| Widget | What it does |
|---|---|
| **Web-Shooter Telemetry** | Sliders for web fluid and pressure, a low-fluid warning, and an **Overdrive** switch that makes the card pulse red |
| **Spidey-Sense Radar** | A sweeping radar where threats appear at random. Click it to add your own and watch the threat level change. |
| **Spider-Bot Network** | Signal bars for three bots, drifting every few seconds |
| **Terminal Feed** | A clock and a live log that the other widgets write to |

It looks like an operating system, but it's a dashboard for fun: the readings are made up.

## Run it

```bash
git clone https://github.com/Benjamin-G-Leo/Project_002_WebOS.git
cd Project_002_WebOS
open OS.html
```

`open` is for macOS. On other systems, double-click `OS.html`. There's nothing to install, but you need an internet
connection for the styles, fonts and background image.

## How it's built

Everything is in [`OS.html`](OS.html):

- **Layout:** a Tailwind CSS grid of frosted-glass cards that stacks on small screens
- **Radar:** drawn on an HTML canvas
- **Behaviour:** plain JavaScript, with one commented section per widget
- **Fonts:** Orbitron and Share Tech Mono

## License

[MIT](LICENSE). A fan project, not affiliated with Marvel or Sony.

---

<sub>Built by [Ben Gary Leo](https://github.com/Benjamin-G-Leo) · [More projects](https://personal-website-ben-c6ea.vercel.app)</sub>
