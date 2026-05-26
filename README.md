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

### Requirements
- [RGBDS](https://rgbds.gbdev.io/) (Rednex Game Boy Development System)
- Any Game Boy emulator (BGB, SameBoy, mGBA)

### Build
```bash
rgbasm -o klotski.o main.asm
rgblink -o klotski.gb klotski.o
rgbfix -v -p 0 klotski.gb
```

### Run
```bash
bgb klotski.gb
# or
sameboy klotski.gb
```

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
