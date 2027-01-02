# Save and Restart (ESC Menu Button)

[SaveAndRestart-v1.2.0.zip](https://github.com/yg66yg/RogueTrader-Mods-Public/releases/download/mods-2027-01-02/SaveAndRestart-v1.2.0.zip) · 作者 / Credit — Antigravity

![SaveAndRestart](SaveAndRestart.png)

## English Description
**Save and Restart (ESC Menu Button) (v1.2.0)**

## Overview
Patches EscMenuBaseView to add a 'Save and Restart' button directly above 'Quit Game' in the ESC pause menu. When clicked (and saving is allowed), it performs a Quick Save, waits for the save to finish, launches a background PowerShell helper to wait for exit and relaunch the game executable, and cleanly quits.

## Key Features

- One-click Save + Quit + Relaunch directly from the ESC menu.
- Respects game's IsSavingAllowed state to prevent unsafe saves.
- Toggleable anytime in UMM.
- Save and Quit is also available.


## Usage & Controls
Press ESC in-game and click 'Save and Restart'.

## Requirements & Compatibility

- Requires [Unity Mod Manager](https://www.nexusmods.com/site/mods/21).
- None (Windows PowerShell required for relaunch).


## Installation

- Download the main archive and extract or install via Unity Mod Manager (UMM).
- Ensure the folder **SaveAndRestart** containing **Info.json** and **SaveAndRestart.dll** is placed inside: `%AppData%\..\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\UnityModManager\`
- Launch the game and verify the mod is enabled in UMM (Ctrl + F10).


[line]

## 中文详细介绍
**保存并重启 (v1.2.0)**

## 模组简介
在 ESC 暂停菜单的「退出游戏」上方新增「保存并重启」按钮。点击后（在允许存档的状态下）自动执行快速存档并等待完成，随后启动后台 PowerShell 进程等待游戏退出并自动重新启动主程序。

## 核心功能

- ESC 菜单一键完成「快速存档 + 退出 + 自动重启游戏」。
- 严格遵循游戏本身的 IsSavingAllowed 存档许可校验。
- 支持在 UMM 中随时开关。
- 另有保存并退出选项。


## 使用方法与设置
游戏内按 ESC 打开菜单，点击「保存并重启」即可。

## 前置要求与兼容性

- 需要安装 [Unity Mod Manager](https://www.nexusmods.com/site/mods/21)。
- 无额外前置 Mod（依赖 Windows 自带 powershell.exe 执行重启）。


## 安装说明

- 下载主文件压缩包，使用 Unity Mod Manager 直接安装或手动解压。
- 确保包含 **Info.json** 与 **SaveAndRestart.dll** 的 **SaveAndRestart** 文件夹位于以下路径：`%AppData%\..\LocalLow\Owlcat Games\Warhammer 40000 Rogue Trader\UnityModManager\`
- 启动游戏，按 Ctrl + F10 打开 UMM 面板确认模组已启用即可。

