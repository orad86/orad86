<h1 align="center">Hi, I'm Orad ✈️</h1>

<p align="center">
  <strong>I build open-source software for aviation.</strong><br/>
  AI agent tooling, in-flight hardware, software-defined radio, and web apps for pilots.
</p>

---

## 🛩️ Projects

| Project | What it does | Try it |
|---|---|---|
| 🤖 [**ai-aero-tools**](https://github.com/orad86/ai-aero-tools) | 49 aviation tools for AI agents: weather, NOTAMs, routing, airports, aircraft performance, flight-planning calculations and maps. Runs as an MCP server for Claude, Cursor and other clients, or as a library for OpenAI and Anthropic function calling. | [npm package](https://www.npmjs.com/package/ai-aero-tools) |
| 🧭 [**flightdeck-pi**](https://github.com/orad86/flightdeck-pi) | A small box for the cockpit. A Raspberry Pi 5 with a u-blox GNSS receiver records the raw NMEA, streams the position over Wi-Fi to iPad nav apps, and serves an offline glass-cockpit display: moving map, PFD and flight plan. Optional IMU and ADS-B traffic. | Simulator runs on any laptop ([quick start](https://github.com/orad86/flightdeck-pi#quick-start)) |
| 📡 [**air-traffic-monitor**](https://github.com/orad86/air-traffic-monitor) | A live air picture of Herzliya (LLHZ) built from its tower radio frequency. An RTL-SDR dongle records each call, speech-to-text transcribes the Hebrew, and an LLM works out who is where in the circuit. | Needs an RTL-SDR receiver ([setup](https://github.com/orad86/air-traffic-monitor#what-you-need)) |
| 🛰️ [**rpi_router_firewall**](https://github.com/orad86/rpi_router_firewall) | A Raspberry Pi router for an airborne Starlink connection. It gives devices on board their own Wi-Fi and lets them reach only approved apps (WhatsApp and Gmail out of the box), enforced at the firewall so VPNs and DNS-over-HTTPS can't get around it. Self-healing, with a phone-friendly admin page. | Needs a Raspberry Pi ([setup](https://github.com/orad86/rpi_router_firewall#readme)) |
| 🗺️ [**notam-viz**](https://github.com/orad86/notam-viz) | Interactive map of Israeli NOTAMs, decoded into plain language and filterable by route, altitude and time. Exports to PDF, GPX or KML, and installs on your phone. | [Live app](https://notam-viz.vercel.app) |
| ☁️ [**cloud-coverage-app**](https://github.com/orad86/cloud-coverage-app) | Hourly low, mid, high and total cloud cover for any place in Israel, from six weather models side by side, so you can see how sure the forecast is. | [Live app](https://cloud-coverage-app.vercel.app) |
| 📒 [**logbook-pdf-converter**](https://github.com/orad86/logbook-pdf-converter) | Turns the flight-hours PDF your operator sends into a CSV for LogTen Pro, ForeFlight, MccPilotLog, AAFelog or Safelog. Runs entirely in your browser; the PDF never leaves your device. | [Live app](https://logbook-pdf-converter.vercel.app) |

## 🧭 What I care about

- **Aviation data that is easy to use.** NOTAMs, weather and radio traffic are public but hard to read. I decode them and put them where pilots and AI agents can use them.
- **AI grounded in real data.** An agent should fetch the METAR, not guess it.
- **Security and guardrails by default.** The MCP server starts locked down, with token auth, rate limits and request caps. The in-flight router enforces its allowlist in the firewall and never fails open. Tools that handle your files run on your device, enforced by a strict Content-Security-Policy and tests, not just a promise. No accounts, no third-party analytics, and no working around other sites' bot protection.

## 🛠️ Stack

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/-MCP-000000)
![Next.js](https://img.shields.io/badge/-Next.js-000?logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/-Vite-646CFF?logo=vite&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/-Vercel-000?logo=vercel&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/-Raspberry%20Pi-A22846?logo=raspberrypi&logoColor=white)

## 📫 Get in touch

Using one of these tools, or building something similar? Open an issue or a PR on any repo above.

<sub>⚠️ Unofficial tools for planning, study and situational awareness. Not for operational navigation or flight planning. The pilot in command decides.</sub>
