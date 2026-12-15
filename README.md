# ASTRA VI

ASTRA VI is a Windows launcher for playing the Xbox Series title on PC, downloading mods, and tracking achievements.

[Download ASTRA VI for Windows x64](https://github.com/milhousegit/VictoryAstra/releases/latest)

## Screenshots

### Home

![ASTRA VI home with play time and achievement progress](docs/screenshots/home.png)

### Ports

![ASTRA VI port browser with compatibility and performance details](docs/screenshots/ports.png)

### Settings

![ASTRA VI settings for play time, shortcuts, and language](docs/screenshots/settings.png)

## Setup

1. Download and extract `ASTRA-VI-win-x64.zip`, then open `AstraVI.exe`.
2. Select the folder containing `game_scarlett_master.exe`.
3. If your port needs NVIDIA DLLs for DLSS or Streamline, download them and select their folder. ASTRA VI checks NVIDIA’s signatures before copying the DLLs to the port. [NVIDIA Streamline](https://github.com/NVIDIA-RTX/Streamline/releases) · [NVIDIA DLSS](https://github.com/NVIDIA/DLSS)
4. Choose a port and select **Install**. The **Play** button shows the progress of the optional achievement bridge build. Once setup is complete, select **Play** to launch the port.

More details are available in the Italian documentation. [User guide](LEGGIMI.txt) · [Launcher notes](AGENT.md)

ASTRA VI downloads the game logo and news on first launch.

## Requirements

- Windows 10 or 11 (x64).
- Rust (`cargo`) and Git for the optional achievement bridge.

## Licenses

Anton and Bebas Neue are distributed under the SIL Open Font License. [Font licenses](licenze/)
