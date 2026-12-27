# Changelog

**English** | [中文](CHANGELOG_zh.md)

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [3.1.1] - 2026-12-28

### Fixed

- Renderer initialization now runs on the game thread from LeviLamina's `AfterUIRenderEvent` instead of a private waiting thread. All event listeners and render hooks are released in `disable()`, so exiting the game no longer leaves LMSS running in the background.

## [3.1.0] - 2026-12-28

First **LeviLamina** release (the classic injected-DLL line ended at 3.0.0).

### Added

- Native LeviLamina client mod: `ll_mod_load` entry, `manifest.json` (`platform: client`), and the unified memory operators required by the loader.
- Dear ImGui statistics overlay: FPS, frame time, CPU / GPU / RAM usage.
- Hardware information window: CPU model / cores / frequency, GPU name / VRAM, memory size / vendor.
- Font-size slider, show/hide hotkey, auto-saved settings and Credits window.
- `lip.toml` / LeviLauncher installation metadata.

### Changed

- Entry point switched from `DllMain` + injected thread to LeviLamina's `LL_REGISTER_MOD` lifecycle.
- DXGI swap-chain hooks (`Present`, `Present1`, `ResizeBuffers`, `ResizeBuffers1`, `ExecuteCommandLists`) are installed through LeviLamina's memory Hook API; rendering stays D3D11On12 + ImGui.
- Mouse capture is now handled through LeviLamina's `MouseInputEvent`.
- Settings moved to `mods/lmss/config/LMSS.json`; logs go to `mods/lmss/data/logs.txt` and the LeviLamina log.
- Target: Minecraft Bedrock 26.60.x client / LeviLamina 26.60.x.

### Known issues

- Game data (position, yaw/pitch, speed, targeted block) is not implemented in the LeviLamina port yet; `Show Game Data` displays `Game Data: N/A`.

## [3.0.0]

Legacy release of the injected-DLL version. See the commit history of the main source repository for details.
