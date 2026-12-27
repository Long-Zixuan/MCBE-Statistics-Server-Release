![LoongLy Software](banner.png)

# LoongLy MCBE Statistics Server（LMSS）

[English](README.md) | **中文** | [更新日志](CHANGELOG_zh.md)

![平台](https://img.shields.io/badge/platform-Bedrock%20%7C%20Windows%20x64-blue)
![加载器](https://img.shields.io/badge/loader-LeviLamina%2026.60-green)

**LMSS** 是一个运行在 Minecraft 基岩版（Windows x64）中的轻量统计悬浮窗。它以
[LeviLamina](https://github.com/LiteLDev/LeviLamina) 客户端模组的形式实现，通过 DXGI
交换链在游戏画面上方绘制一个 Dear ImGui 小窗口。

它的前身是注入式 DLL 版本的 “LoongLy MCBE Statistics Server”；3.1.x 是完整的
LeviLamina 原生模组移植版。
![img1](./screenshot/img1.png)
## 功能

| 功能 | 内容 |
| --- | --- |
| 性能 | FPS、帧时间（ms） |
| 系统占用 | CPU、GPU、内存占用率 |
| 硬件信息 | CPU 型号 / 核心数 / 频率、GPU 名称 / 显存、内存大小 / 厂商 |
| 图形 API | 在 Hardware info 的 GPU 信息中显示当前图形 API（Direct3D 11 / Direct3D 12） |
| 游戏数据 | 坐标、Yaw/Pitch、速度（总速度 / 水平速度 / XYZ 分速度）、当前高亮方块的 ID（没有高亮方块时显示 `Block: N/A`） |
| 悬浮窗 | 字号滑块、显示/隐藏快捷键、JSON 配置自动保存 |
| 其它 | 内嵌 Inter 字体、Credits 窗口 |

> **暂未移植：** 玩家游戏数据（坐标、朝向、速度、指向方块）。
> 打开 `Settings -> Show Game Data` 时界面会显示 `Game Data: N/A`。

## 环境要求

- Windows x64，Minecraft 基岩版 **26.60.x**（GDK / LeviLauncher 客户端）
- 为该实例安装了 **LeviLamina 26.60.x（客户端）**
- 仅支持客户端；LMSS 会 Hook 游戏渲染器，不适用于 BDS 专用服务器

## 安装

### LeviLauncher / lip

在 LeviLauncher 的模组浏览器中搜索 **LoongLy MCBE Statistics Server**，或使用
[lip](https://github.com/LiteLDev/lip) 安装：

```powershell
lip install github.com/Long-Zixuan/MCBE-Statistics-Server-Release
```

包只提供 **client** 一侧，唯一依赖为 `github.com/LiteLDev/LeviLamina 26.60.*`。

### 手动安装

1. 从 [Releases](https://github.com/Long-Zixuan/MCBE-Statistics-Server-Release/releases)
   下载 `lmss-client-windows-x64.zip`。
2. 解压到 `<实例目录>\mods\`，最终目录应为：

```
<实例目录>\mods\lmss\manifest.json
<实例目录>\mods\lmss\lmss.dll
```

3. 用 LeviLauncher 启动实例。

## 使用

- 进入游戏后，**LMSS** 悬浮窗默认显示在屏幕右上角。
- 按 **F3** 显示/隐藏整个悬浮窗。可在 `LMSS.json` 的 `uiKey` 中换成其他 ImGuiKey 值。
- 菜单 `Windows -> Font size`：字号（0.5–4.0）。
- 菜单 `Settings -> Show Game Data`：目前只会显示 `Game Data: N/A`。
- `Hardware info` 与 `Credits` 会打开各自的窗口。

### 配置与日志

| 路径（相对实例目录） | 用途 |
| --- | --- |
| `mods\lmss\config\LMSS.json` | 保存的设置，字段与原版 LMSS 配置相同：`showImGui`、`fontSize`、`uiKey`、`showGameData`。修改后约 3 秒自动保存。 |
| `mods\lmss\data\logs.txt` | LMSS 自己的日志：窗口查找、DXGI Hook、D3D11On12 / ImGui 初始化和错误。 |
| `logs\latest.log` | LeviLamina 日志，LMSS 的信息以 `[lmss]` 开头。 |

如果悬浮窗没有出现，请先查看以上日志。常见原因：LeviLamina 版本与游戏不匹配、
装到了专用服务器，或 `manifest.json` 与 DLL 不匹配。
