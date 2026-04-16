# DarkThrone Suite

**Automated optimizer + auto-battle bot + dashboard for the browser game [DarkThrone](https://darkthronegame.com).**

Logs in to your DarkThrone account and makes sensible in-game decisions every 30 minutes — trains troops, buys gear, upgrades buildings, farms gold/XP from attack + spy targets. Includes a live dashboard of all tracked players with estimated stats.

> ⚠️  The Suite plays YOUR account. It makes real in-game decisions. Make sure you understand what it does before starting it. Stop at any time with the Stop button.

---

## Download & install

Head to the **[Releases](https://github.com/cmdprive/darkthrone-suite/releases/latest)** page and grab `DarkThroneSuite-Setup-vX.Y.Z.exe` (~35 MB).

Double-click to install. No Python, no .bat files. One wizard, optional desktop shortcut, proper uninstaller in Control Panel > Programs.

First launch downloads Chromium (~150 MB, one-time) with a progress splash, then opens the main window.

**Updates are automatic** — when a new release is cut, a gold banner at the top of the Suite window offers a one-click update.

---

## Features

- **Optimizer** — every 30-minute game tick, reads your state and spends all available gold on the highest-value actions (gear upgrades, troop training, building upgrades, fort repairs) based on your chosen strategy profile:
  - 📈 **Grow** — net-worth focus, income + cheap army + XP for unlocks
  - ⚔️ **Combat** — ATK-heavy, maximize offensive power
  - 🛡️ **Defend** — DEF-heavy, survive attacks and PvP
- **Auto-battle** — attacks or spies targets you can safely beat, with three farm modes:
  - 💰 **Gold** — richest targets first
  - ⭐ **XP** — highest-level targets (best XP per turn)
  - 🎯 **Match** — strongest-beatable targets (use your atk efficiently)
- **Dashboard** — live HTML view of every tracked player with estimated stats, published to GitHub Pages
- **Growth chart** — per-tick history of your own stats, rendered as interactive Chart.js plots
- **Intel harvesting** — spy + attack reports automatically update the player database
- **Auto-updater** — new versions detected + installed in one click

---

## Requirements

- Windows 10/11 (x64)
- Internet connection (for first-run Chromium download + auto-updates + game access)

---

## Data & privacy

- Your login session is stored in `%LOCALAPPDATA%\DarkThroneSuite\auth.json` — it never leaves your machine.
- Scraped player data lives in the same folder (CSVs + JSONs).
- **Dashboard publishing** (optional): if you have the companion `darkthrone-estimates` repo set up, the Suite can push its HTML dashboard to GitHub Pages for sharing.

Uninstalling via Control Panel leaves your data folder intact — reinstalling preserves your login.

---

## Development

Source for the Suite lives in a separate private repo. This public repo hosts compiled releases only.

---

## Support

Report bugs at [Issues](https://github.com/cmdprive/darkthrone-suite/issues).

Made by cmdprive.
