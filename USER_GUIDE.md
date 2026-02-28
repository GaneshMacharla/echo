# ECHO — User Guide

## How to Play

### Controls
- **Arrow Keys** — Move (Up / Down / Left / Right)
- **R** — Restart the current level
- **Swipe** — Move on mobile/touch devices
- **Any Key** — Start the game from the title screen

### Goal
Get yourself (and your ghost echoes) to **stand on all pressure plates simultaneously**, then step on the **exit tile** to complete the level.

---

## Game Phases

### 1. Record Phase ⏺
When a level starts, every move you make is silently recorded (up to 64 moves). The arrow tape below the grid shows your recorded moves. Move toward the **exit tile** (purple square).

### 2. Echo Spawn 👻
When you step on the exit, a **ghost (Echo)** is created from your recorded moves. It will loop your exact path forever. You respawn at the start.

### 3. Duet Phase
Now you play alongside your Echo(es). Your ghost replays your old moves while you move freely. You need to **coordinate timing** — be on a plate at the same moment your Echo is on another plate.

### 4. Win ✓
When **all green pressure plates are held down at once** (by you + your echoes) and you're standing on the exit — the level is complete! A particle burst plays and you auto-advance after 2 seconds.

---

## Reading the Screen

| Element | Meaning |
|---|---|
| **Teal circle** | You (the player) |
| **Blue circle (E1)** | Echo ghost #1 |
| **Pink circle (E2)** | Echo ghost #2 |
| **Gold circle (E3)** | Echo ghost #3 |
| **Green circles on floor** | Pressure plates (glow bright when active) |
| **Purple square** | Exit (glows bright when all plates are held) |
| **Dark blocks** | Walls (can't pass through) |

### HUD Elements
- **Top bar** — Shows level name, current phase, and move counter
- **Tape bar** — Displays your recorded moves as arrow symbols (↑ ↓ ← →)

---

## Level Progression

| Level | Grid | Plates | Echoes Needed | Description |
|---|---|---|---|---|
| 1 — Tutorial | 5×5 | 1 | 0 | Just walk to the plate, then the exit. No echo needed. |
| 2 — First Echo | 6×6 | 2 | 1 | Plan your first path so the Echo covers one plate while you stand on the other. |
| 3 — The Cross | 7×7 | 3 | 2 | You'll need two echoes. Think about timing and non-colliding routes. |
| 4 — The Loop | 8×8 | 3 | 2 | One echo might need to backtrack. Introduces loop awareness. |
| 5 — Convergence | 9×9 | 4 | 3 | Full orchestration — all three echoes + you must align at the right moment. |

---

## Tips & Strategy

- **Think backwards** — Plan which plate each echo will cover *before* you start moving.
- **Count your steps** — Echoes loop, so the timing of when they reach a plate depends on your move count.
- **Use R freely** — Restarting clears all echoes. No penalty for experimenting.
- **Watch your echo** — After spawning one, observe its loop to understand the timing before committing your next moves.
- **The tape caps at 64 moves** — If you hit the limit, an echo is auto-created. Keep your paths efficient.
- **Multiple solutions exist** — Each level has 2–3 valid echo paths, so don't get stuck on one approach.
- **Plates must be held simultaneously** — A plate deactivates the moment an entity leaves it.

---

## Technical Info
- **Single HTML file** — Just open `index.html` in any modern browser.
- **No install required** — No dependencies, no backend, no accounts.
- **Browser support** — Chrome 90+, Firefox 88+, Safari 14+, Edge 90+.
- **Mobile** — Touch/swipe controls supported.
- **File size** — Under 50KB.
