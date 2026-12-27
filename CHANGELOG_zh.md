# 更新日志

[English](CHANGELOG.md) | **中文**

本文件记录本项目的所有重要变更。

格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [3.1.1] - 2026-12-28

### 修复

- 渲染初始化改为在游戏线程的 LeviLamina `AfterUIRenderEvent` 中进行，不再创建后台等待线程；`disable()` 会释放全部事件监听与渲染 Hook，退出游戏后不会残留 LMSS 进程/线程。

## [3.1.0] - 2026-12-28

首个 **LeviLamina** 版本（旧的注入式 DLL 版本最后为 3.0.0）。

### 新增

- 原生 LeviLamina 客户端模组：`ll_mod_load` 入口、`manifest.json`（`platform: client`），以及加载器要求使用的统一内存分配运算符。
- Dear ImGui 统计悬浮窗：FPS、帧时间、CPU / GPU / 内存占用率。
- 硬件信息窗口：CPU 型号 / 核心数 / 频率、GPU 名称 / 显存、内存大小 / 厂商。
- 字号滑块、显示/隐藏快捷键、设置自动保存以及 Credits 窗口。
- `lip.toml` / LeviLauncher 安装元数据。

### 变更

- 入口由 `DllMain` + 注入线程改为 LeviLamina 的 `LL_REGISTER_MOD` 生命周期。
- DXGI 交换链 Hook（`Present`、`Present1`、`ResizeBuffers`、`ResizeBuffers1`、`ExecuteCommandLists`）改用 LeviLamina 内存 Hook API 安装；渲染仍为 D3D11On12 + ImGui。
- 鼠标捕获改由 LeviLamina 的 `MouseInputEvent` 处理。
- 设置迁移到 `mods/lmss/config/LMSS.json`，日志写入 `mods/lmss/data/logs.txt` 及 LeviLamina 日志。
- 目标版本：Minecraft 基岩版 26.60.x 客户端 / LeviLamina 26.60.x。

### 已知问题

- 玩家游戏数据（坐标、朝向、速度、指向方块）暂未在 LeviLamina 版中实现；打开 `Show Game Data` 会显示 `Game Data: N/A`。

## [3.0.0]

注入式 DLL 版本的旧版发布。详细内容见主源码仓库的提交历史。
