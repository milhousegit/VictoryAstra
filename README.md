# ASTRA VI

Launcher per Windows (Rust, egui) per i port di GTA VI (titolo `7952987A`).
Non contiene il gioco, port o DLL NVIDIA: avvia port esterni scaricati dalle loro release pubbliche.

## Installazione

1. Scarica lo zip dalla pagina **Releases** (o il repo) ed estrai la cartella dove vuoi,
   comodo accanto ai file del gioco.
2. Apri `AstraVI.exe`. Il primo avvio ha tre passi:
   1. **Cartella del gioco** — quella con `game_scarlett_master.exe`.
   2. **DLL NVIDIA** (DLSS, Streamline) — dalle pagine ufficiali
      [NVIDIA-RTX/Streamline](https://github.com/NVIDIA-RTX/Streamline/releases) e
      [NVIDIA/DLSS](https://github.com/NVIDIA/DLSS). Il launcher verifica la firma NVIDIA
      e le copia nel port. Facoltativo se il port le include.
   3. **Port** — scegline uno e premi Installa.
3. Il launcher compila il ponte achievement (avanzamento nel tasto GIOCA), poi GIOCA avvia il port.

Dettagli in [`LEGGIMI.txt`](LEGGIMI.txt) e [`AGENT.md`](AGENT.md).

## Requisiti

- Windows 10/11 x64.
- Per il ponte achievement (facoltativo): Rust (`cargo`) e `git`.

## Licenze

Font Anton e Bebas Neue: SIL Open Font License (`licenze/`).
Logo del gioco e notizie non sono inclusi: il launcher li scarica al primo avvio.
