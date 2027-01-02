# RTInventory and BetterTypeSorting Compat Patch

[LocalInventoryCompat-v1.0.1.zip](https://github.com/yg66yg/RogueTrader-Mods-Public/releases/download/mods-2027-01-02/LocalInventoryCompat-v1.0.1.zip) · 作者 / Credit — Antigravity

![LocalInventoryCompat](LocalInventoryCompat.png)

## English Description
**RTInventory & BetterTypeSorting Compat Patch (v1.0.1)**

## Overview
Bridges RTInventory, BetterTypeSorting, and InventoryImproved during TypeUp / TypeDown inventory sorting. Preserves InventoryImproved's item filtering (ShouldShowItem), groups items via RTInventory.ItemGroups and WeaponType, delegates intra-group sorting to BetterTypeSorting (ItemsFilter.CompareByType), and aligns rows cleanly with hidden items placed at the end.

## Key Features

- Preserves InventoryImproved hidden/filter state.
- Keeps RTInventory group headers and row alignment.
- Applies BetterTypeSorting sub-type ordering inside each group.
- Idles safely if RTInventory is not installed.


## Usage & Controls
Enable in UMM (configured to LoadAfter RTInventory and BetterTypeSorting).

## Requirements & Compatibility

- Requires [Unity Mod Manager](https://www.nexusmods.com/site/mods/21).
- Designed for RTInventory + BetterTypeSorting (safe if absent).


## Installation

- Download the main archive and extract or install via Unity Mod Manager (UMM).
- Ensure the folder **LocalInventoryCompat** containing **Info.json** and **LocalInventoryCompat101.dll** is placed inside: `%AppData%\..\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\UnityModManager\`
- Launch the game and verify the mod is enabled in UMM (Ctrl + F10).


[line]

## 中文详细介绍
**背包分类与增强兼容补丁 (v1.0.1)**

## 模组简介
解决 RTInventory、InventoryImproved 与 BetterTypeSorting 同时启用时的背包排序冲突：按类型升降序排序时保留 InventoryImproved 的隐藏/过滤结果，按 RTInventory 分组与武器类型归类，组内排序委托给 BetterTypeSorting，并按行对齐换行、将隐藏物品排至末尾。

## 核心功能

- 保留 InventoryImproved 的过滤与隐藏状态。
- 保留 RTInventory 的物品分组与按行对齐换行。
- 组内自动调用 BetterTypeSorting 的子类型排序逻辑。
- 未安装 RTInventory 时自动静默待机，不报错。


## 使用方法与设置
在 UMM 中启用即可（已配置在 RTInventory 与 BetterTypeSorting 之后加载）。

## 前置要求与兼容性

- 需要安装 [Unity Mod Manager](https://www.nexusmods.com/site/mods/21)。
- 推荐搭配 RTInventory 与 BetterTypeSorting 使用（缺失时安全待机）。


## 安装说明

- 下载主文件压缩包，使用 Unity Mod Manager 直接安装或手动解压。
- 确保包含 **Info.json** 与 **LocalInventoryCompat101.dll** 的 **LocalInventoryCompat** 文件夹位于以下路径：`%AppData%\..\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\UnityModManager\`
- 启动游戏，按 Ctrl + F10 打开 UMM 面板确认模组已启用即可。

