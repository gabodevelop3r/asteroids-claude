# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Asteroids clone in pure HTML5 Canvas + vanilla JS (ES6+). No dependencies, no bundler, no tests, no linter. README and code comments are in Spanish.

## Running

Open `index.html` directly in a browser, or serve locally with `npx serve .` (http://localhost:3000). There is no build step.

## Architecture

All game logic lives in a single file, `game.js` (loaded by `index.html`), organized in banner-comment sections:

- **Input**: `keys` (held state) and `justPressed` (edge-triggered). Read one-shot presses via `pressed(code)`, which *consumes* the flag — call it once per frame per key.
- **Entities**: classes `Bullet`, `Asteroid`, `Ship`, `Particle`, each with `update(dt)` / draw methods and a `dead` flag. Dead entities are filtered out of the arrays each frame.
- **Game state**: module-level globals (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`) plus `state` = `'playing' | 'dead' | 'gameover'`, driven by the `update(dt)` state machine and `loop(ts)` via `requestAnimationFrame`.
- **Update/draw**: `update(dt)` handles input, movement, collisions (circle-based via `dist`; ship vs asteroid uses `a.radius * 0.82`), splitting and level progression. `draw()`/`drawHUD()`/`drawOverlay()` render.

Conventions to keep in mind:
- Playfield is fixed at 800×600 (`W`, `H`) and toroidal — use `wrap()` for positions.
- Asteroid size is indexed 1–3 (small/medium/large) into the parallel arrays `RADII`, `SPEEDS`, `POINTS` (index 0 unused). Large asteroids split into medium, medium into small.
- Time is in seconds (`dt`), not frames.
