[中文版](./README_CN.md) | English

# 🧩 Klotski — Game Boy Assembly

[![Assembly](https://img.shields.io/badge/Assembly-GBZ80-8A2BE2.svg)](https://gbdev.io/)
[![Platform](https://img.shields.io/badge/Platform-Game%20Boy-306230.svg)](https://en.wikipedia.org/wiki/Game_Boy)
[![Emulator](https://img.shields.io/badge/Emulator-BGB%20%7C%20SameBoy-blue.svg)](https://bgb.bircd.org/)

A **Klotski (华容道)** sliding block puzzle game written entirely in **Game Boy Z80 assembly**, running on original Game Boy hardware or any GB emulator.

---

## 🎮 Game Overview

Klotski is a classic Chinese sliding puzzle. The goal is to move the largest block (曹操 / Cao Cao) to the exit at the bottom of the board by sliding blocks around without lifting them.

### Features
- Game Boy DMG-compatible (monochrome)
- Tile-based rendering with custom sprite data
- Multiple difficulty stages
- Win/lose state detection
- Button input handling via hardware registers

---

## 🏗 Project Structure

```
klotski-assembly/
├── main.asm        # Entry point, game loop, rendering, input
├── data.inc        # Tile data, sprite definitions, stage layouts
├── report.pdf      # Full project report
├── README.md
└── .gitignore
```

## 🔧 Technical Details

| Component | Detail |
|-----------|--------|
| CPU | Sharp LR35902 (GBZ80) |
| ROM Entry | `$100` (standard GB boot) |
| Display | `LCDCF_ON | LCDCF_OBJON | LCDCF_BGON | LCDCF_BG8000` |
| Palettes | BGP (background), OBP0 (sprites — black/white) |
| Tile Size | 8×8 pixels |
| Origin | (8, 16) px from top-left |

### Hardware Registers Used
- `rLCDC` — LCD control
- `rBGP` / `rOBP0` — Palettes
- `rLY` — Scanline counter (VBlank detection)
- Joypad input register

---

## 🔨 Build & Run

This project was developed using **GBASM**, the Game Boy assembler used in the Digital Systems lab. Alternative: RGBDS.

### Option 1: GBASM (Recommended — matches lab environment)

```bash
# Assemble
gbasm -o klotski.o main.asm

# Link
gblink -o klotski.gb klotski.o

# Fix header
gbfix klotski.gb
```

### Option 2: RGBDS

```bash
rgbasm -o klotski.o main.asm
rgblink -o klotski.gb klotski.o
rgbfix -v -p 0 klotski.gb
```

### Run
```bash
# Any Game Boy emulator works
bgb klotski.gb
# or
sameboy klotski.gb
# or
mgba klotski.gb
```

### Prerequisites
- `hardware.inc` — Game Boy hardware register definitions (included in repo via `data.inc` references; the full `hardware.inc` is available from the [gbdev community](https://gbdev.io/))

---

## 📝 Key Concepts Demonstrated

- Low-level memory-mapped I/O
- Interrupt-driven VBlank synchronization
- Tile map manipulation
- Object Attribute Memory (OAM) management
- Finite state machine game loop

---

## Author

**Tiger (Qingming Li)**  
Digital Systems Capstone  
Coventry University → UCL Data Science & Machine Learning MSc (2026)
