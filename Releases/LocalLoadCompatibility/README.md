# Save Load Compatibility Fix

[LocalLoadCompatibility-v1.0.0.zip](LocalLoadCompatibility-v1.0.0.zip) · 作者 / Credit — Codex

![LocalLoadCompatibility](LocalLoadCompatibility.png)

## English Description
**Save Load Compatibility Fix (v1.0.0)**

## Overview
A stability fix containing 3 Harmony patches to prevent crashes/errors during save loading and menu transitions: (1) IL transpiler in AddFacts replacing UnitFactComponentDelegate.Fact getter with the base generic Fact getter; (2) skipping destroyed UnityEngine.Object callbacks in MainMenuPCView / MainMenuSideBarPCView; (3) guarding CutscenePlayerData.SetPlayer against null CutscenePlayerGateData.

## Key Features

- AddFacts IL Transpiler compatibility patch.
- Destroyed MainMenu view null-check guard.
- Null CutscenePlayerGateData guard.


## Usage & Controls
Works automatically once enabled in UMM.

## Requirements & Compatibility

- Requires [Unity Mod Manager](https://www.nexusmods.com/site/mods/21).
- None.


## Installation

- Download the main archive and extract or install via Unity Mod Manager (UMM).
- Ensure the folder **LocalLoadCompatibility** containing **Info.json** and **LocalLoadCompatibility.dll** is placed inside: `%AppData%\..\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\UnityModManager\`
- Launch the game and verify the mod is enabled in UMM (Ctrl + F10).


[line]

## 中文详细介绍
**读档兼容补丁 (v1.0.0)**

## 模组简介
包含 3 组稳定性 Harmony 补丁，预防读档与切换主菜单时的异常报错：1) 通过 IL Transpiler 修复 AddFacts 的 Fact getter 调用；2) 跳过已销毁的 MainMenuPCView / MainMenuSideBarPCView 回调；3) 拦截 CutscenePlayerData.SetPlayer 的 null 参数并记录日志。

## 核心功能

- AddFacts IL Transpiler 读档兼容修复。
- 主菜单已销毁视图空引用防护。
- CutscenePlayerData.SetPlayer 空参数防护。


## 使用方法与设置
在 UMM 中启用后自动生效。

## 前置要求与兼容性

- 需要安装 [Unity Mod Manager](https://www.nexusmods.com/site/mods/21)。
- 无额外前置依赖。


## 安装说明

- 下载主文件压缩包，使用 Unity Mod Manager 直接安装或手动解压。
- 确保包含 **Info.json** 与 **LocalLoadCompatibility.dll** 的 **LocalLoadCompatibility** 文件夹位于以下路径：`%AppData%\..\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\UnityModManager\`
- 启动游戏，按 Ctrl + F10 打开 UMM 面板确认模组已启用即可。

