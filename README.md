# 🌸 Sakura Siege

A real-time mini MOBA set in a calm Japanese garden. Built in 2 hours at the Eesti Startup vibe coding hackathon.

**▶ Play in the browser:** https://helena-78.github.io/eestistartup-hackathon/

## Goal
Destroy the enemy base (right) before the enemy destroys yours (left). If both bases survive 5 minutes, the side with more base HP wins.

## Features
- 3 lanes (Top, Mid, Bot) with pagoda towers, bases and impassable terrain
- Minion waves every 12 seconds that follow their lanes and path around obstacles
- 3 heroes, each with Q (attack), W (mobility) and E (area) abilities with cooldowns
- An enemy AI hero that farms, fights, uses abilities, retreats at low HP and pushes towers
- HUD: HP bars, cooldowns, kills/deaths, match timer, base health, minimap
- Bonuses: kill gold and shop, levels, Jade Dragon neutral monsters, generated sound
- Easy / Normal / Hard difficulty

## Controls
| Action | Key |
|---|---|
| Move / attack | Click (left or right) |
| Abilities | Q / W / E (aim with the cursor) or click the ability buttons |
| Shop (at base) | B |
| Pause menu | Esc |
| Mute | M |
| Fullscreen (desktop app) | F11 |

## Run locally
- **Browser:** open `index.html` in Chrome or Edge. It works offline with no install.
- **Windows app:** download `SakuraSiege-Windows-x64.zip` from Releases, extract it and run `Sakura Siege.exe`.

## Tech
HTML5 + vanilla JavaScript, Canvas 2D, SVG portraits, Web Audio API, packaged for Windows with Electron. A single file with no dependencies.
