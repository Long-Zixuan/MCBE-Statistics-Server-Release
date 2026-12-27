![LoongLy Software](banner.png)

# LoongLy MCBE Statistics Server (LMSS)

**English** | [中文](README_zh.md) | [Changelog](CHANGELOG.md)

![Platform](https://img.shields.io/badge/platform-Bedrock%20%7C%20Windows%20x64-blue)
![Loader](https://img.shields.io/badge/loader-LeviLamina%2026.60-green)
![License](https://img.shields.io/badge/license-AGPL--3.0-blue)

LMSS is a lightweight in-game statistics overlay for **Minecraft: Bedrock Edition** on Windows x64.
It is a client-side mod built on [LeviLamina](https://github.com/LiteLDev/LeviLamina) and draws a small Dear ImGui
panel over the game through the DXGI swap chain.

It started as the injected "LoongLy MCBE Statistics Server" DLL; version 3.1.0 is a native LeviLamina port.

## Features

| Feature | What you get |
| --- | --- |
| Performance | FPS and frame time (ms) |
| System usage | CPU, GPU and RAM usage |
| Hardware info | CPU model / core count / frequency, GPU name / VRAM, memory size / vendor |
| Overlay | Font-size slider, show/hide hotkey, auto-saved JSON settings |
| Extras | Embedded Inter font, Credits window |

> **Not ported yet:** player game data (position, yaw/pitch, speed, targeted block).
> If `Settings -> Show Game Data` is enabled, the overlay shows `Game Data: N/A`.

## Requirements

- Windows x64, Minecraft: Bedrock Edition **26.60.x** (GDK / LeviLauncher client)
- **LeviLamina 26.60.x (client)** installed for the same instance
- Client only. LMSS hooks the game renderer and is not a dedicated-server mod.

## Installation

### LeviLauncher / lip

Search for **LoongLy MCBE Statistics Server** in LeviLauncher's mod browser, or install with
[lip](https://github.com/LiteLDev/lip):

```powershell
lip install github.com/Long-Zixuan/MCBE-Statistics-Server-Release
```

The package targets the **client** side; its only dependency is
`github.com/LiteLDev/LeviLamina 26.60.*`.

### Manual

1. Download `lmss-client-windows-x64.zip` from
   [Releases](https://github.com/Long-Zixuan/MCBE-Statistics-Server-Release/releases).
2. Extract it into `<instance>\mods\`. The result must be:

```
<instance>\mods\lmss\manifest.json
<instance>\mods\lmss\lmss.dll
```

3. Launch the instance with LeviLauncher.

## Usage

- The **LMSS** window is shown in the top-right corner by default.
- **F3** toggles the whole overlay. Change `uiKey` in `LMSS.json` to use another ImGuiKey value.
- Menu `Windows -> Font size`: slider 0.5–4.0.
- Menu `Settings -> Show Game Data`: shows `Game Data: N/A` for now.
- `Hardware info` and `Credits` open their own windows.

### Configuration and logs

| Path (relative to the instance) | Purpose |
| --- | --- |
| `mods\lmss\config\LMSS.json` | Saved settings. Same fields as the classic LMSS config: `showImGui`, `fontSize`, `uiKey`, `showGameData`. Written about 3 s after a change. |
| `mods\lmss\data\logs.txt` | LMSS's own log: window detection, DXGI hooks, D3D11On12 / ImGui initialization and errors. |
| `logs\latest.log` | LeviLamina log. LMSS messages appear with the `[lmss]` prefix. |

If the overlay does not appear, check these logs first. The most common causes are a LeviLamina version
that does not match the game, installing LMSS into a dedicated server, or a `manifest.json` / DLL mismatch.

## Build from source

The LeviLamina source lives in the `Levi/` folder of
[MCBE-Statistics-Server](https://github.com/Long-Zixuan/MCBE-Statistics-Server).

```powershell
cd Levi
xmake f -P . -c -y -p windows -a x64 -m release --target_type=client
xmake -P .
.\pack.ps1
```

Requirements: xmake 3.x, Visual Studio 2022 (MSVC toolchain + Windows SDK 10.0.26100), LLVM `clang-cl`.
The first xmake run downloads LeviLamina 26.60.14, LeviBuildScript, Dear ImGui 1.92.4-docking and nlohmann_json.

The packaged mod is written to `Levi\dist\lmss-client-windows-x64.zip`; the same filename is referenced by `lip.toml`.

## Compatibility

- Built against the LeviLamina **26.60.14** client SDK; also verified on LeviLamina **26.60.13**
  with Minecraft Bedrock **1.26.60.05** (Windows).
- Other 26.60.x builds will probably work, but are not tested. The LeviLamina major/minor version must match the game.

## Credits

- Original LMSS / MCBE-Statistics-Server by **LoongLy (Long-Zixuan)**.
- [LeviLamina](https://github.com/LiteLDev/LeviLamina) — Bedrock Edition mod loader.
- [Dear ImGui](https://github.com/ocornut/imgui) by Omar Cornut (MIT).
- The ImGui present-hook rendering approach is based on
  [MCBE-DLL-Menu](https://github.com/h-arvs/MCBE-DLL-Menu) by h-arvs (CC BY 4.0).
- Inter font by Rasmus Andersson (SIL Open Font License 1.1).

## License

GNU Affero General Public License v3.0 — see [LICENSE](LICENSE).
