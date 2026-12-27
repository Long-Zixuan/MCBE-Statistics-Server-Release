# 发布说明（维护者）

当前版本号为 `3.1.0`。发版前需要同步这些位置：

- `Levi/xmake.lua`：`set_version("3.1.0")` 与 modpacker 的 `modVersion = "3.1.0"`
- `Levi/manifest.json`：`"version": "3.1.0"`
- `Levi/src/Version.h`：`LMSS_VERSION "3.1.0"`
- `Levi/src/gui/GUI.cpp`：Credits 窗口中的版本文字
- `Levi-Release/lip.toml`：`version = "3.1.0"`
- `CHANGELOG.md` / `CHANGELOG_zh.md`：添加对应版本条目

## 发布步骤

1. **构建并打包**：在 `Levi\` 目录执行 `.\pack.ps1`（或手动 xmake，见 README）。

   产物为 `Levi\dist\lmss-client-windows-x64.zip`。压缩包根目录必须是 `lmss/`，其中包含
   `lmss.dll` 与 `manifest.json`：

   ```
   lmss/lmss.dll
   lmss/manifest.json
   ```

2. **推送本仓库**并创建 tag `v3.1.0`（`lip.toml` 里的版本号不带 `v`，Release 的 tag 带 `v`）。

3. 在 GitHub 创建 **Release**（tag 选择 `v3.1.0`），并把
   `lmss-client-windows-x64.zip` 上传为 Release 附件。

   `lip.toml` 使用的地址是：

   ```
   https://github.com/Long-Zixuan/MCBE-Statistics-Server-Release/releases/download/v3.1.0/lmss-client-windows-x64.zip
   ```

   附件文件名必须保持为 `lmss-client-windows-x64.zip`，否则 lip 安装会 404。

4. 确认仓库 `main` 分支根目录有 `icon.png`，`lip.toml` 的 `logo` 指向它的 raw 地址；
   README 引用的 `banner.png` 与 `LICENSE` 也应一起提交。

5. 安装验证：

   ```powershell
   lip install github.com/Long-Zixuan/MCBE-Statistics-Server-Release
   ```

   应安装到客户端的 `mods/lmss/`（`lmss.dll` + `manifest.json`）。启动游戏后
   `logs/latest.log` 应出现 `[lmss]` 开头的日志，右上角应出现 LMSS 悬浮窗。

## 注意

- 本仓库只负责发布物与说明；源码和构建脚本在主仓库
  [MCBE-Statistics-Server](https://github.com/Long-Zixuan/MCBE-Statistics-Server) 的 `Levi/` 目录。
- 目标游戏：Minecraft Bedrock 26.60.x（Windows x64 客户端），依赖
  `github.com/LiteLDev/LeviLamina 26.60.*`。仅支持客户端，不提供专用服务器版本。
