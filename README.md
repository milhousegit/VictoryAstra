# ASTRA VI

ASTRA VI is a Windows launcher for playing the Xbox Series title on PC, downloading mods, and tracking achievements.

[Download ASTRA VI for Windows x64](https://github.com/milhousegit/VictoryAstra/releases/latest)

## What's new in 0.5

- **0.5.1 home**: the background fills the page and blurs towards the bottom. Left: game logo, port and version, ready state (with a button when a port or launcher update is out), **Play**, preload and the **Single player / Online · FasterMP** switch. Right: two frosted panels, total play time with this week and a 7-day chart, and the latest achievements with completion.
- **New look**: a grouped sidebar (Play / Library / More) and flat dark pages.
- **Port**: a list with a detail panel: install the latest or **an older release**, update, open the port's own launcher, uninstall, GitHub, folder, release notes and log.
- **Own pages** for Achievements, Saves, Port status (PortWatch Lab milestones and scores) and Release notes.
- **Settings**: a side list with new **Updates** (ASTRA VI updates itself from GitHub, SHA-256 checked, the old exe kept as `AstraVI.old.exe`; automatic updates optional), **Storage and cache** (space used by ports and shader caches), **Custom ports** (up to three GitHub repositories) and, in PC Setup, Git, Rust and C++ Build Tools for the achievement bridge, installable with winget in a visible window.
- Achievements, the achievement bridge and the single player / online split work as before.

## Screenshots

### Home

![ASTRA VI home with full-page background, Play, play time and latest achievements](docs/screenshots/home.png)

### Achievements

![ASTRA VI achievements page with gamerscore and filters](docs/screenshots/achievements.png)

### Port status

![ASTRA VI port status with PortWatch Lab milestones and scores](docs/screenshots/ports.png)

### Settings

![ASTRA VI settings with launcher updates](docs/screenshots/settings.png)

## Setup

1. Download and extract `ASTRA-VI-win-x64.zip`, then open `AstraVI.exe`.
2. Select the folder containing `game_scarlett_master.exe`.
3. If your port needs NVIDIA DLLs for DLSS or Streamline, download them and select their folder. ASTRA VI checks NVIDIA’s signatures before copying the DLLs to the port. [NVIDIA Streamline](https://github.com/NVIDIA-RTX/Streamline/releases) · [NVIDIA DLSS](https://github.com/NVIDIA/DLSS)
4. Choose a port (VODKA recommended) and select **Install**. With VODKA, LarpCity or larp-more-better, Astra also downloads FasterMP for online play, switched off. The **Play** button shows the progress of the optional achievement bridge build. Once setup is complete, select **Play** to launch the port.

More details are available in the Italian documentation. [User guide](LEGGIMI.txt) · [Launcher notes](AGENT.md)

ASTRA VI downloads the game logo and news on first launch.

## Ports

**Port** lists three ports: **VODKA** (recommended, every mod works there), **LarpCity** and **larp-more-better**. All ports share one saves folder (VODKA's data folder): Astra links each port's `saves` there before it starts, and a port's own earlier saves are kept in its `save-backups`. larp-more-better opens its Desktop Launcher the first time, to pick settings; after that **Play** starts the game directly, borderless fullscreen, with the achievement bridge (rebuilt for every new version). **Suo launcher** on the Port page opens the Desktop Launcher again.

## Mods

Open **Mods** with the port you play. Each confirmed mod has its own card, for the selected port; a mod that does not work on that port says so. **Install** downloads the author's release, checks its SHA-256 and copies the files into the port; a mod that needs a loader installs it first. **Uninstall** removes the files Astra installed (if still unmodified) and the downloaded package, and removes the loader when no other mod uses it. Astra checks each author's latest release once per start and offers **Update to vX** when a new one is out.

| Mod | What it does | Installed with | Ports |
| --- | --- | --- | --- |
| Dispatch Life 4.3.0 | Jobs, car showrooms and a personal garage | | all (`bin\hid.dll` on LarpCity and larp-more-better) |
| Palmshift 0.1.1 | Buy cars from the phone, delivered | VISE 0.7.1 (script extender) | all (VISE beside `bin\larp.exe` on the larp ports) |
| Bank Balance Editor 0.1.10 | Unlocked, editable bank balance | VIper 0.3.12 (loader) | VODKA |
| Homestead 0.2.0-rc.14 | Buy and customise properties | set up by Astra, no setup app needed | VODKA |
| Real Brands 1.0.1 | Real brands on shops and signs | manual: **Download from site**, then **Install from file** | all |

Astra does the Homestead setup steps itself for your VODKA (program and pictures in `%LOCALAPPDATA%\Homestead`, startup file in `mods`). Purchases, homes and saves are never touched, also when you uninstall it. Homestead wants VODKA's data folder outside the game folder; start the game once with VODKA before installing it. Real Brands is hosted on a site that blocks automatic downloads, so Astra installs the file you downloaded and checks its file names.

## Online (FasterMP)

FasterMP works on every port with a mod loader: VODKA, LarpCity and larp-more-better. When ASTRA VI installs one of them, or the first time you select one installed earlier, it downloads the latest [FasterMP](https://github.com/traidy2222/FasterMP) release (`sixm.dll`, `sixm_host.dll`, checked against the release's `SHA256SUMS.txt`) into that port. It starts switched off. On the larp ports it goes in the `mods` folder above `bin`.

- **SINGLE PLAYER** (under **Play**): your normal story save, with your mods and achievements.
- **ONLINE · FASTERMP**: free roam multiplayer. Astra moves the FasterMP DLLs into `mods`, takes the single-player mods out of the port and hides achievements (play time still counts). In game, F8 opens the server list. Switching back to **SINGLE PLAYER** restores your mods.

FasterMP keeps its own free-roam slots and does not touch your story saves. To host, run the FasterMP server package from its release page.

## Update

From 0.5, ASTRA VI can update itself: **Settings → Updates**. To update an existing installation, close ASTRA VI and copy the contents of the ZIP's `AstraVI` folder into your current launcher folder. The ZIP contains the launcher, artwork, documentation and achievement catalog. Your existing settings, play time, saves, ports and downloaded mods stay in their folders.

## Requirements

- Windows 10 or 11 (x64).
- Rust (`cargo`) and Git for the optional achievement bridge.

## Licenses

The launcher is distributed under GPL-3.0-or-later. The matching Rust source archive is attached to each release. [Launcher license](LICENSE)

Anton and Bebas Neue are distributed under the SIL Open Font License. [Font licenses](licenze/)

Some 0.5 features are inspired by [AmericasLauncher](https://github.com/isaac-btw/AmericasLauncher) (GPL-3.0); they were written from scratch, no code or assets copied. [Notice](licenze/AmericasLauncher-NOTICE.txt)
