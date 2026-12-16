# AGENT.md — ASTRA VI (launcher)

Istruzioni per chi (persona o agente) lavora su questa installazione del launcher.

## Cos'è

ASTRA VI è un launcher per Windows (Rust, egui) per il titolo `7952987A`. Non contiene
il gioco, un motore proprio, DLL NVIDIA né altri programmi: avvia **port esterni**
scaricati dalle loro release pubbliche (per esempio VODKA, larp) e ne gestisce
impostazioni, salvataggi, ore di gioco e achievement.

Il vecchio motore integrato «Victory Astra» è ritirato: non si sceglie e non si avvia più.

## Struttura

```
<cartella del launcher>\
  AGENT.md                 questo file
  README.md
  AstraVI.exe            il launcher
  LEGGIMI.txt            istruzioni per l'utente
  assets\                sfondo e logo del launcher (logo del gioco e notizie si scaricano)
  data\                  dati del launcher (creati al primo avvio)
    achievements-catalog.json   catalogo achievement del titolo (pubblico)
    config.json          cartella del gioco, lingua, tempo pregresso
    playtime.json        ore contate dal launcher
    layer.txt            port scelto
    backups\  logs\      copie di sicurezza e log
  licenze\               licenze dei font (SIL OFL)
  .layers\               port installati (creata quando se ne installa uno)
```

## Primo avvio

Senza `data\config.json` si apre il primo avvio in tre passi:

1. **Cartella del gioco** (quella con `game_scarlett_master.exe`); se è nella cartella sopra la trova da sola.
2. **DLL NVIDIA** (DLSS, Streamline): link alle pagine ufficiali NVIDIA su GitHub; il launcher
   cerca le DLL nella cartella scelta, ne verifica la firma «NVIDIA Corporation» e le copia
   nelle cartelle `dlss\` e `streamline\` del port solo dove mancano. Facoltativo.
3. **Port**: Installa scarica la release pubblica in `.layers\<port>\`; un port già
   presente accanto (per esempio `..\Vodka`) risulta «cartella locale».

Poi il launcher compila il ponte achievement; GIOCA mostra l'avanzamento e si sblocca alla fine.
Il motore (`engine` in `config.json`) è solo quello scelto: una `victory.exe` trovata in giro non vale.

## Regole di lavoro

- Usare solo codice pubblico e documentazione autorizzata. Niente SDK riservati,
  librerie proprietarie non autorizzate o materiale proveniente da leak.
- Non modificare i file originali del gioco, non aggirare protezioni.
- Non avviare il gioco: lo avvia l'utente.
- Prima di scrivere `config.json`, `playtime.json` o le impostazioni di un port, farne
  una copia in `data\backups\`. Le prove con foto (`--shot`) non scrivono mai i dati veri.
- Non salvare in questi file nomi, indirizzi, percorsi personali o credenziali.
- Un cambiamento alla volta, verificato, con la possibilità di tornare indietro.

## Funzioni principali

- **Port**: elenco dai dati pubblici di PortWatch, installa / aggiorna / scollega, tasto per
  il launcher originale di VODKA.
- **Mod**: le release supportate si scaricano dagli autori con verifica SHA-256. Gli archivi e
  le preferenze per port restano in `mods\.astra-library\`. Il launcher registra i file che ha
  copiato in `.astra-mods\` nella cartella del port e conserva i file preesistenti.
- **Impostazioni**: voci del port in uso (per VODKA `launcher-config.json` e `settings.ini`,
  compreso Reflex 2 Frame Warp), PC Setup (controlli del PC; per VODKA può installare il
  runtime `nvngx_latewarp.dll` verificando SHA-256 e firma NVIDIA), scheda Launcher
  (tempo di gioco pregresso, azzeramento delle ore).
- **Ore di gioco**: contate solo mentre il port gira; il tempo fermo sulla preparazione degli
  shader (riga del log del port) viene tolto a fine sessione.
- **Ponte achievement** (facoltativo): ricompila il port con un modulo che scrive gli sblocchi
  nel file del launcher. Serve Rust (`cargo`) e `git` installati; senza, gli achievement
  restano «non attivi» e il resto funziona.

## Prove

`AstraVI.exe --shot <file.png> --tab play|port|settings|setup|launcher|log` salva una foto
della finestra senza scrivere i dati. Variabili utili: `ASTRA_LAUNCHER_DIR`,
`ASTRA_NO_BRIDGE=1`, `ASTRA_SHOT_DELAY_MS`.
