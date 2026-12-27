![LoongLy Software](banner.png)

# LoongLy MCBE Statistics Server（LMSS）

[English](README.md) | **中文** | [更新日志](CHANGELOG_zh.md)

![平台](https://img.shields.io/badge/platform-Bedrock%20%7C%20Windows%20x64-blue)
![加载器](https://img.shields.io/badge/loader-LeviLamina%2026.60-green)
![许可证](https://img.shields.io/badge/license-AGPL--3.0-blue)

**LMSS** 是一个运行在 Minecraft 基岩版（Windows x64）中的轻量统计悬浮窗。它以
[LeviLamina](https://github.com/LiteLDev/LeviLamina) 客户端模组的形式实现，通过 DXGI
交换链在游戏画面上方绘制一个 Dear ImGui 小窗口。

它的前身是注入式 DLL 版本的 “LoongLy MCBE Statistics Server”；3.1.0 是完整的
LeviLamina 原生模组移植版。

## 功能

| 功能 | 内容 |
| --- | --- |
| 性能 | FPS、帧时间（ms） |
| 系统占用 | CPU、GPU、内存占用率 |
| 硬件信息 | CPU 型号 / 核心数 / 频率、GPU 名称 / 显存、内存大小 / 厂商 |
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

## 从源码构建

LeviLamina 版源码位于
[MCBE-Statistics-Server](https://github.com/Long-Zixuan/MCBE-Statistics-Server) 仓库的 `Levi/` 目录。

```powershell
cd Levi
xmake f -P . -c -y -p windows -a x64 -m release --target_type=client
xmake -P .
.\pack.ps1
```

需要：xmake 3.x、Visual Studio 2022（MSVC 工具链 + Windows SDK 10.0.26100）、
LLVM `clang-cl`。首次运行 xmake 会下载 LeviLamina 26.60.14、LeviBuildScript、
Dear ImGui 1.92.4-docking 和 nlohmann_json。

打包产物为 `Levi\dist\lmss-client-windows-x64.zip`，与 `lip.toml` 中引用的文件名一致。

## 兼容性

- 使用 LeviLamina **26.60.14** 客户端 SDK 构建；已在 LeviLamina **26.60.13** +
  Minecraft 基岩版 **1.26.60.05**（Windows）上验证。
- 其它 26.60.x 版本理应可用，但未逐一测试。LeviLamina 的主/次版本必须与游戏版本匹配。

## 致谢

- 原版 LMSS / MCBE-Statistics-Server：**LoongLy（Long-Zixuan）**
- [LeviLamina](https://github.com/LiteLDev/LeviLamina) —— 基岩版模组加载器
- [Dear ImGui](https://github.com/ocornut/imgui)（作者 Omar Cornut，MIT）
- ImGui Present Hook 渲染方案参考 [MCBE-DLL-Menu](https://github.com/h-arvs/MCBE-DLL-Menu)
  （作者 h-arvs，CC BY 4.0）
- Inter 字体：Rasmus Andersson（SIL Open Font License 1.1）

## 许可

GNU Affero General Public License v3.0，见 [LICENSE](LICENSE)。
