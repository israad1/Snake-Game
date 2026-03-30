# 🐍 Snake Game — MIPS Assembly

```
  ██████  ███    ██  █████  ██   ██ ███████
 ██       ████   ██ ██   ██ ██  ██  ██
 ███████  ██ ██  ██ ███████ █████   █████
      ██  ██  ██ ██ ██   ██ ██  ██  ██
 ███████  ██   ████ ██   ██ ██   ██ ███████
```

> A fully functional **Snake Game** written in **MIPS Assembly**, running on a simulated processor with memory-mapped I/O for real-time pixel rendering and keyboard input.

---

## Table of Contents

- [Overview](#overview)
- [Files](#files)
- [How It Works](#how-it-works)
- [Controls](#controls)
- [Memory-Mapped I/O](#memory-mapped-io)
- [Game Logic](#game-logic)
- [Bonus: Rainbow Cursor](#bonus-rainbow-cursor)
- [Circuit Files](#circuit-files)
- [How to Run](#how-to-run)

---

## Overview

This project implements the classic **Snake Game** at the bare metal level — no operating system, no standard library, no high-level abstractions. Every pixel, every keypress, and every game-over condition is handled directly in **MIPS assembly language**, talking to hardware registers through memory-mapped I/O.

The game runs on a **128×126 pixel display** and responds to real-time keyboard input using W/A/S/D controls.

---

## Files

| File | Description |
|------|-------------|
| `snake2.asm` | Main Snake Game — full game loop with movement, collision, and rendering |
| `rainbowcursor.asm` | Bonus demo — a rainbow-cycling pixel cursor controlled with WASD |
| `Proj2starter.circ` | Logisim starter circuit (Project 2) |
| `Project P3.circ` | Logisim circuit (Project 3) |
| `final.circ` | Final Logisim circuit |

---

## How It Works

The game is structured as a tight **polling loop** that:

1. Reads the keyboard input register every frame
2. Updates the snake's direction based on the key pressed
3. Moves the snake head by one pixel in the current direction
4. Checks for boundary collisions → triggers **Game Over**
5. Writes the new pixel position to the display

All of this is done with raw MIPS instructions — `lw`, `sw`, `beq`, `bne`, `slt`, `addi` — no abstractions, no shortcuts.

```
┌─────────────────────────────────────────────────┐
│                   GAME LOOP                      │
│                                                  │
│  Poll Keyboard ──► Update Direction              │
│        │                  │                      │
│        │                  ▼                      │
│        │           Move Snake Head               │
│        │                  │                      │
│        │                  ▼                      │
│        │         Check Boundaries                │
│        │           /           \                 │
│        │       In Bounds      Out of Bounds      │
│        │          │                │             │
│        │     Draw Pixel       GAME OVER          │
│        │          │                              │
│        └──────────┘                              │
└─────────────────────────────────────────────────┘
```

---

## Controls

| Key | Action |
|-----|--------|
| `W` | Move **Up** |
| `A` | Move **Left** |
| `S` | Move **Down** |
| `D` | Move **Right** |

The snake starts at the **center of the screen** `(64, 63)` moving **right**.

Boundary-aware: pressing a direction that would immediately move out of bounds is ignored — no accidental wall-clipping.

---

## Memory-Mapped I/O

The game communicates with hardware by reading/writing specific memory addresses:

| Address | Hex | Purpose |
|---------|-----|---------|
| `65408` | `0xFF80` | Keyboard ready flag — `1` if a key was pressed |
| `65412` | `0xFF84` | Keyboard data — ASCII code of pressed key |
| `65424` | `0xFF90` | Display X coordinate |
| `65428` | `0xFF94` | Display Y coordinate |
| `65432` | `0xFF98` | Pixel color (RGB) |
| `65436` | `0xFF9C` | Write trigger — write `0` to commit the pixel |

After reading a keypress, the ready flag at `0xFF80` is reset to `0` to allow the next keypress to be captured.

---

## Game Logic

### Register Map

| Register | Role |
|----------|------|
| `$s0` | Screen width (`128`) |
| `$s1` | Screen height (`126`) |
| `$s2` | Snake head X position |
| `$s3` | Snake head Y position |
| `$s4` | X direction (`-1`, `0`, or `1`) |
| `$s5` | Y direction (`-1`, `0`, or `1`) |

### Collision Detection

Four boundary checks run every frame using `slt` (set-if-less-than):

```asm
slt $t0, $s2, $0     # snakeX < 0  → left wall
slt $t0, $s0, $s2    # snakeX > 128 → right wall
slt $t0, $s3, $0     # snakeY < 0  → top wall
slt $t0, $s1, $s3    # snakeY > 126 → bottom wall
```

Any collision jumps to `game_over`, an infinite loop — the game freezes, leaving the trail visible on screen.

---

## Bonus: Rainbow Cursor

`rainbowcursor.asm` is a standalone demo that showcases **memory-mapped display I/O** with a twist: the pixel drawn at the cursor changes color every frame, cycling through a hand-crafted **12-color rainbow palette** stored on the stack.

### The Palette

```
Red → Red-Orange → Yellow → Green-Yellow → Green → Cyan-Green
→ Cyan → Cyan-Blue → Blue → Blue-Magenta → Magenta → Red-Magenta
```

Colors are built by bit-shifting and combining RGB channel values:

```asm
addi $t0, $0, 255    # max channel value
sll  $t1, $t0, 8     # shift into green channel
sll  $t2, $t0, 16    # shift into red channel
```

The color index cycles using modulo 12 via the `div` instruction and `mfhi` (move-from-hi, which gives the remainder).

---

## Circuit Files

The `.circ` files are **Logisim** circuit designs associated with this project:

- `Proj2starter.circ` — starter template for Project 2
- `Project P3.circ` — Project 3 circuit implementation
- `final.circ` — final, complete circuit design

These circuits likely implement the underlying processor or memory architecture that the assembly code targets.

---

## How to Run

This project is designed to run in **MARS** (MIPS Assembler and Runtime Simulator) or a compatible MIPS simulator with bitmap display and keyboard I/O support.

### Steps

1. **Open MARS** (or your MIPS simulator)
2. Load `snake2.asm`
3. Configure the **Bitmap Display** tool:
   - Unit width: `1` pixel
   - Unit height: `1` pixel
   - Display width: `128`
   - Display height: `128`
   - Base address: `0xFF90` (or as required by your simulator)
4. Enable the **Keyboard and Display MMIO Simulator**
5. Assemble and Run (`F3` → `F5`)
6. Click on the display window to ensure it receives keyboard focus
7. Use **W / A / S / D** to control the snake

> **Tip:** Run `rainbowcursor.asm` first to verify your display and keyboard I/O are configured correctly before running the full game.

---

## Built With

- **Language:** MIPS Assembly (`.asm`)
- **Simulator:** MARS / Compatible MIPS Simulator
- **Circuit Design:** Logisim
- **Display:** Memory-Mapped Bitmap I/O
- **Input:** Memory-Mapped Keyboard I/O

---

*Low-level. No dependencies. Just registers, memory, and pixels.*
