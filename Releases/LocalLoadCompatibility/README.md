# Save Load Compatibility Fix

[LocalLoadCompatibility-v1.0.1.zip](https://github.com/yg66yg/RogueTrader-Mods-Public/releases/download/mods-2027-01-02/LocalLoadCompatibility-v1.0.1.zip) · 作者 / Credit — Codex

![LocalLoadCompatibility](LocalLoadCompatibility.png)

## English Description
**Save Load Compatibility Fix (v1.0.1)**

## Overview
Fixes errors during save loading, dialogue transitions and return to the main menu. Version 1.0.1 corrects the owner lookup for the Untargetable component on lightweight NPCs. Both activation and removal keep the original game logic.

## Key Features

- AddFacts IL Transpiler compatibility patch.
- Destroyed MainMenu view null-check guard.
- Null CutscenePlayerGateData guard.
- Lightweight NPC support for Untargetable and AddFacts during loading and cleanup. On lightweight NPCs only, skips features whose factory requires a full unit.
- Guards against missing idle triggers and character markers during transitions.
- Fixes a formatting exception in the diagnostic for a missing two-handed weapon component. The underlying warning remains visible.


## Usage & Controls
Works automatically once enabled in UMM.

## Requirements & Compatibility

- Requires [Unity Mod Manager](https://www.nexusmods.com/site/mods/21).
- Back up your saves and close the game before updating.


## Installation

- Download the main archive and extract or install via Unity Mod Manager (UMM).
- Ensure the folder **LocalLoadCompatibility** containing **Info.json** and **LocalLoadCompatibility.dll** is placed inside: `%AppData%\..\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\UnityModManager\`
- Launch the game and verify the mod is enabled in UMM (Ctrl + F10).


---

## 中文详细介绍
**读档兼容补丁 (v1.0.1)**

## 模组简介
修复读档、进入对话和返回主菜单时的多类异常。1.0.1 修正了轻量 NPC 读取“不可选中”状态时的类型转换错误，设置和解除状态都保留游戏原有逻辑。

## 核心功能

- AddFacts IL Transpiler 读档兼容修复。
- 主菜单已销毁视图空引用防护。
- CutscenePlayerData.SetPlayer 空参数防护。
- 轻量 NPC 在载入和解除“不可选中”状态时可正确读取所属角色，添加和移除效果（AddFacts）时也支持轻量角色。仅对轻量 NPC 跳过必须依赖完整单位才能创建的特性。
- 切换场景、进入对话时，防止访问已失效的待机触发器和角色标记。
- 修复双手武器组件缺失时的日志格式异常，保留原有报错信息。


## 使用方法与设置
在 UMM 中启用后自动生效。

## 前置要求与兼容性

- 需要安装 [Unity Mod Manager](https://www.nexusmods.com/site/mods/21)。
- 更新前请先备份存档并关闭游戏。


## 安装说明

- 下载主文件压缩包，使用 Unity Mod Manager 直接安装或手动解压。
- 确保包含 **Info.json** 与 **LocalLoadCompatibility.dll** 的 **LocalLoadCompatibility** 文件夹位于以下路径：`%AppData%\..\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\UnityModManager\`
- 启动游戏，按 Ctrl + F10 打开 UMM 面板确认模组已启用即可。

