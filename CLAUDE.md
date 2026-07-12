# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Vanilla-JS Tetris: HTML5 Canvas + CSS, zero dependencies, no build step, no tests. Three source files only: `index.html`, `style.css`, `game.js`.

## Running

Open `index.html` directly, or serve statically for a cleaner reload cycle:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

There is nothing to build, lint, or test — changes to `game.js` take effect on browser refresh.

## Architecture (game.js)

All logic lives in `game.js` (~300 lines) as module-scope functions over shared `let` globals (`board`, `current`, `next`, `score`, `level`, `dropInterval`, …). No classes, no modules.

- **Board model**: `board` is a `ROWS × COLS` matrix; each cell is `0` (empty) or a color index `1–7`. That same index keys into `COLORS` and identifies the piece type in `PIECES`.
- **Pieces** are square matrices. Rotation = `rotateCW` (transpose + reverse). `tryRotate` applies basic wall kicks by testing horizontal offsets `[0, -1, 1, -2, 2]`.
- **`collide(shape, x, y)`** is the single source of truth for legality — every move, rotation, drop, ghost projection, and spawn check calls it. When adding mechanics, gate them through `collide` rather than re-deriving bounds.
- **Game loop** (`loop`) is `requestAnimationFrame`-driven, accumulating `dt` into `dropAccum` and dropping one row when it exceeds `dropInterval`.
- **Lifecycle**: `spawn` promotes `next` → `current`; if the fresh piece already collides it calls `endGame`. `lockPiece` = `merge` + `clearLines` + `spawn`. `init` resets all globals and is also the restart handler.

## Constants coupling (important)

Board dimensions are duplicated across files. If you change `COLS`, `ROWS`, or `BLOCK` in `game.js`, you MUST also update `width`/`height` of `<canvas id="board">` in `index.html` to `COLS*BLOCK × ROWS*BLOCK`, or rendering desyncs from the model.

## Conventions

- Code, identifiers, and comments are English; UI strings and the README are Spanish. Match this when editing.
- `'use strict'` at the top of `game.js`; ES6+ syntax throughout.
