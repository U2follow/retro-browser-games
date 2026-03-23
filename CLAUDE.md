# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Games

These are zero-dependency static HTML files. Open them directly in any modern browser:

```
start shooter.html
start tictactoe.html
```

Or via the shell: `start "" "C:\Users\shane daly\OneDrive\Desktop\Claude1\shooter.html"`

There is no build step, no package manager, no bundler, and no server required.

## Repository Conventions

- **Single-file architecture**: Each game lives entirely in one `.html` file — markup, styles, and script all inline. Do not split into separate files.
- **No external JS libraries**: Google Fonts (`Orbitron`) is the only external dependency. All logic is vanilla JS.
- **Commit + push on every meaningful change**: After each feature or fix, commit with a descriptive message and push to `origin/master` on GitHub (`https://github.com/U2follow/retro-browser-games`).

## shooter.html Architecture

The script block is organized in declaration order — each section depends only on what's above it:

| Section | Purpose |
|---|---|
| `CFG` | Single source of truth for all tuning values (speeds, HP, damage, wave formula, difficulty scaling) |
| `C` | Color palette — all neon hex values. Match this palette for any new visuals. |
| `input` | Plain object holding keyboard, mouse, and touch state. Read by `Player.update()`. |
| `Particle` / `ParticleSystem` | Pooled particle effects. `ParticleSystem` has factory methods: `deathBurst`, `muzzleFlash`, `hit`. |
| `Bullet` | Moves each frame, deactivates when off-canvas. Drawn with a trailing line + glow. |
| `Player` | Reads `input`, moves, rotates to aim angle (`Math.atan2`), fires `Bullet`s. Drawn as pixel-art composite (legs, body, head, gun arm) rotated by `this.angle`. |
| `Enemy` (base) + `BasicEnemy` / `FastEnemy` / `TankEnemy` | All enemies move toward the player. `FastEnemy` adds zigzag + motion trail. `TankEnemy` renders its own HP bar. |
| `WaveManager` | Builds a staggered `spawnQueue` per wave, tracks `aliveCount`, advances wave→level on clear. Difficulty applied at spawn time via `CFG.speedScale(level)` / `CFG.hpScale(level)`. |
| `Game` | Top-level loop. Owns all entity arrays. Calls `_checkCollisions()` (circle-circle only). Manages state machine: `menu → playing → gameover`. |
| Event listeners | Keyboard, mouse, and touch handlers at the bottom. Touch split: left 45% of screen = joystick, right = aim+fire. |

**Coordinate system**: Fixed logical 800×600. Canvas is CSS-scaled to fill the viewport. All mouse/touch coordinates must be transformed via `toCanvas(clientX, clientY)` before use.

**Adding a new enemy type**: add an entry to `CFG.ENEMY`, create a class extending `Enemy`, add a `case` in `WaveManager._spawn()`, and include it in `CFG.waveCounts()`.

## Visual Style Rules

- Background `#080818`, all UI text in Orbitron font
- Neon palette: cyan `#4cc9f0`, pink `#ff4d6d`, purple `#c77dff`, yellow `#ffd60a`, green `#39ff14`
- CRT effect is a CSS-only overlay (`#crt` div with `repeating-linear-gradient` scanlines + `::after` vignette) — never remove it
- HUD is drawn on the canvas (not HTML elements) so it renders beneath the CRT overlay
