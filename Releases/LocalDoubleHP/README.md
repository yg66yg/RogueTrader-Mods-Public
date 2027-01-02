# Enemy HP Diminishing Curve (DifficultyMod Addon)

[LocalDoubleHP-v1.3.0.zip](https://github.com/yg66yg/RogueTrader-Mods-Public/releases/download/mods-2027-01-02/LocalDoubleHP-v1.3.0.zip) · 作者 / Credit — 666622

![LocalDoubleHP](LocalDoubleHP.png)

## English Description
**Enemy HP Diminishing Curve (DifficultyMod Addon) (v1.3.0)**

## Overview
An addon for DifficultyMod that patches EnemyHitPointsPercentModifier to 200% and intercepts UnitDifficultyModifiersManager.AddPercentModifier for enemy HitPoints, recalculating the bonus percentage as Math.Round(30000.0 / (100 + hp.BaseValue)). This gives low-HP enemies a meaningful boost while preventing high-HP bosses from becoming absurd bullet sponges.

## Key Features

- Dynamic diminishing HP scaling formula: round(30000 / (100 + BaseHP)).
- Integrates directly with DifficultyMod presets.


## Usage & Controls
Install alongside DifficultyMod; activates automatically.

## Requirements & Compatibility

- Requires [Unity Mod Manager](https://www.nexusmods.com/site/mods/21).
- Requires DifficultyMod.


## Installation

- Download the main archive and extract or install via Unity Mod Manager (UMM).
- Ensure the folder **LocalDoubleHP** containing **Info.json** and **Curve.dll** is placed inside: `%AppData%\..\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\UnityModManager\`
- Launch the game and verify the mod is enabled in UMM (Ctrl + F10).


[line]

## 中文详细介绍
**敌人生命递减倍率 (v1.3.0)**

## 模组简介
DifficultyMod 的配套难度曲线补丁：将 EnemyHitPointsPercentModifier 基准回调设为 200%，并在敌方单位计算生命百分比加成时应用递减公式 Math.Round(30000.0 / (100 + hp.BaseValue))，使低血量杂兵获得较高倍率提升、高血量 Boss 保持合理倍率不至于过度膨胀。

## 核心功能

- 敌人生命递减倍率公式：round(30000 / (100 + 基础生命))。
- 直接集成并覆写 DifficultyMod 的敌人生命预设曲线。


## 使用方法与设置
需配合 DifficultyMod 一同安装，启用后自动生效。

## 前置要求与兼容性

- 需要安装 [Unity Mod Manager](https://www.nexusmods.com/site/mods/21)。
- 强依赖前置 Mod：DifficultyMod。


## 安装说明

- 下载主文件压缩包，使用 Unity Mod Manager 直接安装或手动解压。
- 确保包含 **Info.json** 与 **Curve.dll** 的 **LocalDoubleHP** 文件夹位于以下路径：`%AppData%\..\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\UnityModManager\`
- 启动游戏，按 Ctrl + F10 打开 UMM 面板确认模组已启用即可。

