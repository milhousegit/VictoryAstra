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

## Mods

Open **Mods → Install with Astra** with a supported port selected. **Install** downloads the author's release from GitHub, checks its SHA-256, and copies the files into the port's mod folder. **Disable** removes files installed by Astra if they are still unmodified. Downloaded packages stay in the local library.

| Mod | Supported port versions | Requirements |
| --- | --- | --- |
| VI Trainer 1.0.0 | VODKA 0.7.1–0.7.6 | Game build 1.0.2.1 |
| Vice Restoration 1.0.0 | VODKA 0.7.5, Larp 1.3.0 | Game build 1.0.2.1, F4 menu and ViceHook |
| Lucia Morph 0.8.1 | VODKA 0.7.5–0.7.6 | Game build 1.0.2.1 and ViceHook |

When you switch ports, Astra applies compatible packages and remembers which mods you enabled or disabled for each port. The rest of the PortWatch catalog links to the authors' releases. Vice Restoration installs the add-on and its required data files. The optional theme is available from the author.

To update an existing installation, close ASTRA VI and copy the contents of the ZIP's `AstraVI` folder into your current launcher folder. The ZIP contains the launcher, artwork, documentation and achievement catalog. Your existing settings, play time, saves, ports and downloaded mods stay in their folders.

## Requirements

- Windows 10 or 11 (x64).
- Rust (`cargo`) and Git for the optional achievement bridge.

## Licenses

The launcher is distributed under GPL-3.0-or-later. The matching Rust source archive is attached to release v0.3.0. [Launcher license](LICENSE)

Anton and Bebas Neue are distributed under the SIL Open Font License. [Font licenses](licenze/)
