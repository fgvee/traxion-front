# Traxion Front — Plan

A 1v1 conquest.io-style browser strategy game. Plain HTML, CSS and JavaScript. One canvas. No build tools.

## Stages

Tick a stage only when it works and is committed.

- [ ] **1. Map** — a full-screen canvas with a random land map. Each point on a grid is land or water. Land is grey, water is dark blue. A button makes a new map.
- [ ] **2. Two players** — land next to two start points turns red (player) and blue (bot). Nothing else yet.
- [ ] **3. Taking land** — click one of your own land cells, then a neutral land cell. Troops move there and the cell becomes yours. Show the troop number on each cell.
- [ ] **4. Attacking** — attacks on the enemy's land are allowed. A cell changes owner when the attacker has more troops than the defender.
- [ ] **5. Bot** — a simple bot for blue. Every second it sends troops from its cells to the nearest neutral cell.
- [ ] **6. Win and lose** — a win/lose screen, a restart button, and a display of how many cells each player owns.
- [ ] **7. Feel** — smooth colour change when a cell changes owner, a small sound on attack, a troop counter.
- [ ] **8. Title screen** — a start screen with the Traxion Front name and a Play button.
- [ ] **9. Polish** — better bot, map shapes, touch support for phones.
- [ ] **10. Publish** — runs as a static site from the repository root (index.html) so GitHub Pages can serve it.

## Rules for the coding agent

- One stage per change. Do not change other files unless the stage needs it.
- After each stage, say what you changed and how to test it.
- Ask before renaming or deleting existing files.
- Reference images (if present) are in the `reference` folder. Use them for layout, colours and feel only. Do not copy another game's name, logo or art.
