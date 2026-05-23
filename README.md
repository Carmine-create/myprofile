# 👨‍💻 Carmine D'Alise   
**macOS Developer** · Web & Automation · Digital Ecosystems  

> *Building seamless digital experiences, from responsive frontends to intelligent home ecosystems.*

![macOS](https://img.shields.io/badge/macOS-15.0-000000?logo=apple&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-5.9-FA7343?logo=swift)
![Node.js](https://img.shields.io/badge/Node.js-20.x-339933?logo=nodedotjs)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025.1-18BFFF?logo=homeassistant)

---

## 🖥️ My Development Universe on Mac

I develop entirely on **macOS**, leveraging the power of Apple silicon, automation with `launchd`, and a modern containerized workflow via OrbStack/Docker.

- **Editors:** Neovim + VS Code (Insiders)
- **Terminal:** Warp + zsh (powerlevel10k)
- **Environment:** asdf-vm, Homebrew, Swift Package Manager, pnpm

---

## 🌐 Web & Frontend Craftsmanship

| Area | Technologies |
|------|--------------|
| Frameworks | Next.js 14, Astro, Nuxt 3 |
| Styling | Tailwind CSS, shadcn/ui, Framer Motion |
| Backend | Hono, FastAPI, Supabase, Prisma |
| Deployment | Vercel, Cloudflare Pages, Coolify on a Mac mini |

> 🚀 **Latest project:** *Domotic‑UI* – a unified control panel for smart devices with real‑time WebSocket updates.

---

## 🏠 Domotics & Home Automation

I design open, privacy‑first smart homes using **Home Assistant** as the core orchestrator, running on a dedicated Mac mini.

### Core stack
- **Hubs & radios:** Zigbee2MQTT + Sonoff/Zhaga, Z-Wave JS UI, Matter (Apple HomeKit bridge)
- **DIY nodes:** ESP32 + ESPHome (custom sensors, blinds, HVAC)
- **Automation logic:** Node‑RED, native HA automations, Python scripts triggered by webhooks
- **Dashboards:** Fully kiosk‑locked iPad + companion macOS menu bar app (SwiftUI)

📡 *All local traffic, zero cloud dependency.*

---

## 📱 Digital Development & Integrations

Beyond pure web and home automation, I build bridges between systems:

- **macOS native apps** (SwiftUI, Widgets, Hotkeys) that interact with web APIs and MQTT
- **CLI tools** written in Rust / Swift Argument Parser to automate dev workflows
- **Home‑Lab orchestration:** Prometheus + Grafana on a Mac Studio, monitoring all services
- **AI augmentation:** Local LLMs (Ollama + Mistral) for log analysis and natural‑language home commands

---

## 📂 Featured Repositories

| Repo | Description |
|------|-------------|
| [**domo-dash**](https://github.com/yourname/domo-dash) | Next.js dashboard for HA – interactive floorplan + energy monitoring |
| [**mac-mqtt-bridge**](https://github.com/yourname/mac-mqtt-bridge) | Swift daemon exposing macOS sensors (battery, CPU, focus status) to MQTT |
| [**ha-blueprints**](https://github.com/yourname/ha-blueprints) | Reusable YAML blueprints for advanced HA automations |
| [**alfred-domotic-workflow**](https://github.com/yourname/alfred-domotic-workflow) | Control lights, scenes, and climate via Alfred on macOS |

---

## 🧰 Toolchain & Automation (macOS first)

```bash
# My typical development environment on a MacBook Pro M3
brew install node pnpm rust swift-format orbstack
asdf plugin add nodejs && asdf install nodejs 20.11.0

# Domotic development – run HA instance locally
git clone https://github.com/home-assistant/core
cd core && script/setup && hass -c ./config
