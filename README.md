<div align="center">

<img src="docs/icon.svg" width="88" alt="Terminal window with a radar">

# SPIDER-NET // WebOS

**A Spider-Verse "operating system" dashboard in a single HTML file.<br>My first HTML project.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-no_framework-F7DF1E?logo=javascript&logoColor=black)
[![License: all rights reserved](https://img.shields.io/badge/License-All_rights_reserved-6B7280)](LICENSE)

[**Widgets**](#widgets) · [**Run it**](#run-it) · [**How it works**](#how-it-works) · [**The logic**](#the-logic)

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

## How it works

```mermaid
flowchart LR
  U["You<br/>sliders, switch, clicks"] --> W["Widgets"]
  T["Timers<br/>every 1, 2 and 3 seconds"] --> W
  W --> S["Update the screen"]
  W -->|"log()"| F["Terminal feed"]
```

There's no server and nothing is saved. Widgets react to you or to a timer, update themselves, and report to the feed.

## The logic

| Widget | How it decides |
|---|---|
| **Telemetry** | Below 20% fluid it warns you to reload. Above 4,500 PSI it says the pressure is critical. Otherwise it's stable. |
| **Radar** | Every 2 seconds there's a 35% chance of a new threat, which slowly fades. Each one adds 12.5 points to the threat level. |
| **Threat badge** | *Secure* up to 15%, *Tingling* above that, and *Danger* above 40% |
| **Spider-Bots** | Every 3 seconds each signal drifts by up to 6 points, staying between 5 and 100. Below 15% it logs a warning. |
| **Terminal feed** | Adds the time to each message and keeps the latest 50 |

**Drawing the radar.** The browser redraws it for every frame: clear it, draw the rings, draw 30 fading lines for the sweep,
then draw the threats a little fainter than before.

## Why these tools

| Technology | What it does here | Why it fits |
|---|---|---|
| **HTML** | The page and its widgets | The best place to start learning the web; it opens in any browser |
| **Tailwind CSS** | Layout and colours | Loads from a link, so there's nothing to install or build |
| **Custom CSS** | Frosted glass, sliders and the Overdrive pulse | Covers the effects Tailwind doesn't |
| **JavaScript** | Makes the widgets work | Built into the browser, so no framework is needed |
| **Canvas** | The radar | Suited to a picture that's redrawn constantly |

## What each file does

| File | What it does |
|---|---|
| [`OS.html`](OS.html) | The whole project. Styles are at the top, the widgets in the middle, and the script at the bottom, in this order: helpers, clock, telemetry, radar, Spider-Bots and boot messages. |
| [`LICENSE`](LICENSE) | Terms of use: all rights reserved |

## License

**All rights reserved.** You're welcome to read the code, but you may not copy, reuse, modify or deploy it without written
permission. See [LICENSE](LICENSE).

A fan project, not affiliated with Marvel or Sony.

---

<sub>Built by [Ben Gary Leo](https://github.com/Benjamin-G-Leo) · [More projects](https://personal-website-ben-c6ea.vercel.app)</sub>
