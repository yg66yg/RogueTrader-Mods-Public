# Half Veil Degradation (50 Percent)

[HalfVeilDegradation-v1.1.0.zip](https://github.com/yg66yg/RogueTrader-Mods-Public/releases/download/mods-2027-01-02/HalfVeilDegradation-v1.1.0.zip) · 作者 / Credit — Antigravity

![HalfVeilDegradation](HalfVeilDegradation.png)

## English Description
**Half Veil Degradation (50%) (v1.1.0)**

## Overview
Hooks VeilThicknessCounter.Value setter so every increase to Veil Degradation is halved (50%). Odd increments are accurately preserved via remainder accumulation so nothing is lost or rounded unfairly, while veil reduction and out-of-combat clearing remain vanilla.

## Key Features

- 50% slower Veil Degradation buildup from psychic powers and warp events.
- Accurate remainder accumulation for odd increments (e.g., +1 every other time).
- Vanilla veil reduction and clearing untouched.


## Usage & Controls
Works automatically once enabled in UMM.

## Requirements & Compatibility

- Requires [Unity Mod Manager](https://www.nexusmods.com/site/mods/21).
- None.


## Installation

- Download the main archive and extract or install via Unity Mod Manager (UMM).
- Ensure the folder **HalfVeilDegradation** containing **Info.json** and **HalfVeilDegradation.dll** is placed inside: `%AppData%\..\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\UnityModManager\`
- Launch the game and verify the mod is enabled in UMM (Ctrl + F10).


[line]

## 中文详细介绍
**障壁恶化增速减半 (50%) (v1.1.0)**

## 模组简介
拦截 VeilThicknessCounter.Value 属性写入，使所有导致亚空间障壁恶化上升的数值增速减半（50%），并通过余数累计精确处理奇数增量；障壁下降与脱战清零（ClearVeil / ResetValueOutOfCombat）保持原版不变。

## 核心功能

- 灵能施法与亚空间事件导致的障壁恶化增速减半（50%）。
- 精确余数累计机制，奇数增量也不会丢失或异常。
- 不影响原版的障壁降低与脱战清零效果。


## 使用方法与设置
在 UMM 中启用后自动生效，无需额外设置。

## 前置要求与兼容性

- 需要安装 [Unity Mod Manager](https://www.nexusmods.com/site/mods/21)。
- 无额外前置依赖。


## 安装说明

- 下载主文件压缩包，使用 Unity Mod Manager 直接安装或手动解压。
- 确保包含 **Info.json** 与 **HalfVeilDegradation.dll** 的 **HalfVeilDegradation** 文件夹位于以下路径：`%AppData%\..\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\UnityModManager\`
- 启动游戏，按 Ctrl + F10 打开 UMM 面板确认模组已启用即可。

