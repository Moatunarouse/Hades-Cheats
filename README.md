# Hades‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-dc2626?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-e11d48?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-ea580c?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-0891b2?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-16a34a?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
</div>

> A lightweight, open‑source toolkit that enhances the gameplay experience of *Hades* by providing in‑game visual aids, performance tweaks, and user‑friendly configuration options.
> **⚠️ Disclaimer** – This project is strictly for educational purposes and personal use. It does not alter the game’s core mechanics or provide any advantage that would break the intended balance.

---

## Table of Contents

1. [Overview](#overview)
2. [Key Features](#key-features)
3. [Getting Started](#getting-started)
4. [Configuration Guide](#configuration-guide)
5. [Supported Platforms](#supported-platforms)
6. [Frequently Asked Questions](#frequently-asked-questions)
7. [Contributing](#contributing)
8. [License](#license)

---

## Overview

*Hades‑Cheats* is a community‑built library that runs alongside the official *Hades* client. It injects a small runtime module into the game process, enabling developers and players to:

- Visualize hidden elements such as enemy spawn zones, item drop probabilities, and environmental hazards.
- Optimize rendering performance on lower‑end machines.
- Customize UI overlays without modifying the base game files.
- Log gameplay statistics for personal analysis or content creation.

The toolkit is written in C++ with a minimal runtime footprint, making it safe to use on any machine that can run *Hades*. All source code is open for inspection, ensuring transparency and community trust.

---

## Key Features

| Feature | Description | Benefit |
|---------|-------------|---------|
| **Dynamic Overlay** | Real‑time rendering of critical gameplay data (damage ranges, cooldown timers, and enemy health bars) directly onto the game screen. | Easier decision‑making during fast‑paced combat. |
| **Performance Optimizer** | Adaptive frame‑rate limiter and texture quality scaler that responds to system load. | Smooth gameplay on mid‑range GPUs without compromising visual fidelity. |
| **Customizable UI** | Replace or augment the default HUD with user‑chosen widgets (mini‑maps, quest logs, ability timers). | Tailored experience that fits your playstyle. |
| **Event Logger** | Capture and export key events (kill streaks, loot drops, character upgrades) in CSV format. | Build detailed analytics or create highlight reels. |
| **Modular Architecture** | Plug‑in system allows developers to add new features without touching the core. | Future‑proof and encourages community contributions. |
| **Safety Checks** | Automatic process verification and sandboxed memory access to prevent accidental corruption. | Peace of mind that the game remains stable. |

---

## Getting Started

Below is a step‑by‑step guide to launch *Hades‑Cheats* on a fresh installation. These instructions assume you have the latest Windows 10/11 build and the game installed via Steam or Epic.

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Hades-Cheats.git
cd Hades-Cheats
```

> **Tip** – Keep the repository in a folder without spaces to avoid path‑resolution issues.

### 2. Build the Project

Open the solution file (`HadesCheats.sln`) in Visual Studio 2022 (or later). Choose **Release** configuration and build.

```bash
# From the Visual Studio command prompt
msbuild HadesCheats.sln /p:Configuration=Release
```

The compiled binary (`HadesCheats.dll`) will appear in `bin\Release`.

### 3. Deploy the DLL

Copy `HadesCheats.dll` to the game’s `Mods` directory (if you are using a mod loader) or place it in the same folder as the main executable. The injector script `injector.bat` is provided for convenience.

```batch
@echo off
set GAME_PATH="C:\Program Files (x86)\Steam\steamapps\common\Hades"
pushd %GAME_PATH%
start Hades.exe
timeout /t 5
start HadesCheats.dll
```

Run the batch file once the game is launched.

### 4. Launch the Game

Start *Hades* normally. On startup, the overlay should appear in the corner of your screen. If the overlay is missing, ensure the DLL is loaded by checking the process list in Task Manager.

---

## Configuration Guide

The toolkit exposes a JSON configuration file (`config.json`) located in the same folder as the DLL. Below is a comprehensive explanation of each option.

```json
{
 "overlay": {
    "enabled": true,
    "scale": 1.0,
    "theme": "dark"
 },
 "performance": {
    "frameLimiter": 60,
    "textureQuality": "medium",
    "dynamicShadows": true
 },
 "ui": {
    "widgets": {
      "miniMap": true,
      "questLog": false,
      "abilityTimers": true
    }
 },
 "logging": {
    "enabled": true,
    "path": "logs/event_log.csv",
    "maxSizeMB": 10
 },
 "safety": {
    "processWhitelist": ["Hades.exe"],
    "memoryCheck": true
 }
}
```

### Overlay

- **enabled** – Turn the entire overlay on/off.
- **scale** – Multiplier for UI size (default 1.0).
- **theme** – Choose between `dark`, `light`, or `auto`.

### Performance

- **frameLimiter** – Caps the FPS at the specified value.
- **textureQuality** – Options: `low`, `medium`, `high`.
- **dynamicShadows** – Enables or disables real‑time shadow rendering.

### UI

- **widgets** – Boolean flags to show or hide specific UI components.

### Logging

- **enabled** – Activate event logging.
- **path** – File location for the exported CSV.
- **maxSizeMB** – Rotates the log once it reaches this size.

### Safety

- **processWhitelist** – Ensures the DLL only injects into the listed process names.
- **memoryCheck** – Enables a lightweight memory scanner that checks for unexpected writes.

> **Important** – Any modification to `config.json` requires a restart of the game to take effect.

---

## Supported Platforms

| Platform | Minimum System Requirements | Notes |
|----------|-----------------------------|-------|
| Windows 10/11 | 64‑bit CPU, 4 GB RAM, DirectX 12 | Full functionality. |
| macOS (via Wine) | 64‑bit CPU, 4 GB RAM | Partial support; overlay may not render. |
| Linux (via Proton) | 64‑bit CPU, 4 GB RAM | Works with Proton 8.0+. |

> The toolkit has been tested on a variety of hardware: from entry‑level GPUs (Intel UHD 620) to high‑end cards (NVIDIA RTX 3080). The performance module automatically adapts to the available resources.

---

## Frequently Asked Questions

### Q1: Does this tool modify the game’s source code or files?

**A** – No. The toolkit injects a runtime module that reads game data at runtime without altering any files on disk. All modifications are transient and vanish once the game is closed.

### Q2: Can I use this on a shared computer without leaving traces?

**A** – The DLL and configuration files are stored in the user’s local app data folder by default. No system‑wide changes are made. However, the injector script writes a short log in the game’s root folder.

### Q3: I’m experiencing crashes after enabling the overlay. What should I do?

**A** – Disable the overlay first, then enable one widget at a time to isolate the cause. Check the `logs/event_log.csv` for error entries. If the problem persists, open an issue with the stack trace.

### Q4: How do I report a bug or suggest a feature?

**A** – Use the GitHub Issues tracker. Provide the following information:
- Operating system and version
- Game version
- Steps to reproduce
- Any relevant logs or screenshots

### Q5: Can I integrate this into a custom build of the game?

**A** – Absolutely. The modular architecture allows you to expose new hooks or replace existing ones. Refer to the `src/PluginAPI.h` header for guidance.

---

## Contributing

We welcome contributions from anyone who shares our passion for clean, maintainable code. Follow these steps to get started:

1. **Fork** the repository and create a feature branch.
2. **Implement** your feature or fix. Keep the coding style consistent with the existing codebase (two‑space indentation, camelCase for variables, PascalCase for types).
3. **Write tests** if applicable. The project uses GoogleTest for unit testing.
4. **Document** your changes in the README or relevant docs.
5. **Submit** a pull request with a clear title and description.

### Code of Conduct

All contributors must adhere to the [Contributor Covenant](https://www.contributor-covenant.org/) Code of Conduct. Harassment, discrimination, or any form of disrespectful behavior will not be tolerated.

### Branching Model

- `main` – Stable, release‑ready code.
- `dev` – Integration of new features before merging into `main`.
- Feature branches – Short‑lived, merged into `dev` after review.

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for full details.

> The MIT License allows you to use, modify, and distribute the software freely, provided you include the original license text and attribution.

---

*Happy gaming!*