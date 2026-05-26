[English](./README.md) | 中文版

# 🧩 华容道 — Game Boy 汇编游戏

[![Assembly](https://img.shields.io/badge/Assembly-GBZ80-8A2BE2.svg)](https://gbdev.io/)
[![Platform](https://img.shields.io/badge/平台-Game%20Boy-306230.svg)](https://en.wikipedia.org/wiki/Game_Boy)
[![Emulator](https://img.shields.io/badge/模拟器-BGB%20%7C%20SameBoy-blue.svg)](https://bgb.bircd.org/)

完全使用 **Game Boy Z80 汇编语言**编写的华容道滑块解谜游戏，可在原版 Game Boy 硬件或任意 GB 模拟器上运行。

---

## 🎮 游戏概述

华容道是中国经典滑块解谜游戏。目标是将最大的方块（曹操）通过滑动其他滑块移到棋盘底部的出口。

### 功能特性
- Game Boy DMG 兼容（单色）
- 基于瓦片的渲染，自定义精灵数据
- 多个难度关卡
- 胜利/失败状态检测
- 通过硬件寄存器处理按键输入

---

## 🏗 项目结构

```
klotski-assembly/
├── main.asm        # 入口点、游戏主循环、渲染、输入处理
├── data.inc        # 瓦片数据、精灵定义、关卡布局
├── report.pdf      # 完整项目报告
├── README.md
└── .gitignore
```

## 🔧 技术细节

| 组件 | 详情 |
|------|------|
| CPU | Sharp LR35902 (GBZ80) |
| ROM 入口 | `$100`（标准 GB 启动） |
| 显示控制 | `LCDCF_ON \| LCDCF_OBJON \| LCDCF_BGON \| LCDCF_BG8000` |
| 调色板 | BGP（背景），OBP0（精灵 — 黑白） |
| 瓦片尺寸 | 8×8 像素 |
| 坐标原点 | 左上角偏移 (8, 16) 像素 |

### 使用的硬件寄存器
- `rLCDC` — LCD 控制
- `rBGP` / `rOBP0` — 调色板
- `rLY` — 扫描线计数器（VBlank 检测）
- 手柄输入寄存器

---

## 🔨 构建与运行

### 前提条件
- [RGBDS](https://rgbds.gbdev.io/)（Rednex Game Boy 开发系统）
- 任意 Game Boy 模拟器（BGB、SameBoy、mGBA）

### 构建
```bash
rgbasm -o klotski.o main.asm
rgblink -o klotski.gb klotski.o
rgbfix -v -p 0 klotski.gb
```

### 运行
```bash
bgb klotski.gb
# 或
sameboy klotski.gb
```

---

## 📝 核心技术要点

- 底层内存映射 I/O 编程
- 中断驱动的 VBlank 同步
- 瓦片地图操作
- OAM（对象属性内存）管理
- 有限状态机游戏循环

---

## 作者

**Tiger（李庆明）**  
数字系统毕业设计  
考文垂大学 → UCL 数据科学与机器学习硕士（2026）
