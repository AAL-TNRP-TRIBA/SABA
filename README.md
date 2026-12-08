# SABA

**AAL > TNRP > SABA**

SABA is a free fan project by Animorph Allocations (AAL), from the makers of The Nimbus Recompilation Project (TNRP). It is a small native app for Linux, Windows and Android that holds three classic Game Boy Advance Sonic Advance adventures. There is no emulator underneath. You bring your own game files.

**Official website:** [nimbusrecomp.org](https://nimbusrecomp.org/)

## The three SABA games

All three cartridges live together in one library, one app and one crossplay lobby for Linux, Windows and Android:

* **Sonic Advance (GBA, USA)** (in app card: Speedster Advance 1, game ID ASOE78): 1 to 4 players, with online versus crossplay, Quick Match and optional HD asset packs.
* **Sonic Advance 2 (GBA, USA)** (in app card: Speedster Advance 2, game ID A2NE78): 1 to 4 players, with online versus crossplay, Quick Match and optional HD asset packs.
* **Sonic Advance 3 (GBA, USA)** (in app card: Speedster Advance 3, game ID B3SE78): 1 to 4 players, with online versus crossplay, Quick Match and optional HD asset packs.

What sets SABA apart:

* One finished native app for Linux, Windows and Android. Nothing to build.
* Online play for 2 to 4 players with rollback and crossplay across Linux, Windows and Android, with Quick Match, public games, friends and parties.
* Local multiplayer for 2 to 4 players on one device.
* Optional compressed HD asset packs (BC7 up to 4x on PC, ASTC on Android) that load before play.
* Crisp scaling up to 8x in native quality at the original 59.7 frames per second.

## Online play: rollback, with the numbers

Online play uses rollback. Your own buttons act at once, the other players' inputs are predicted, and when a prediction turns out wrong the game quietly rewinds and replays the few frames in question. A short loss of signal does not freeze the game.

* Input delay: 1 frame on fast links.
* Prediction window: up to 45 frames for 2 players and 30 frames for 3 or 4 players.
* Every 60 frames all players compare the complete game state. A single difference is reported as a desync.
* Automatic direct path punching with relay fallback keeps play smooth across home networks and mobile connections.

Measured on Alpha 1.0 release candidates across Linux, Windows and Android:

* Sonic Advance, 4 players online across Linux and Windows: 47,635 frames, 2,379 state comparisons, **0 desyncs**.
* Sonic Advance 2, 4 players online across Linux and Windows: 52,980 frames, 2,646 state comparisons, **0 desyncs**.
* Sonic Advance 3, 4 players online across Linux and Windows: 31,254 frames, 1,560 state comparisons, **0 desyncs**.
* Sonic Advance, Windows and Android handheld online: 36,827 frames, 613 state comparisons, **0 desyncs**, 0 stalls, 59.7 frames per second.
* Sonic Advance 2, Linux and Android handheld online: 34,417 frames, 573 state comparisons, **0 desyncs**.
* Sonic Advance 3, Linux and Android handheld online: 36,064 frames, 601 state comparisons, **0 desyncs**, 0 stalls.

## Downloads

**[SABA Alpha 1.0 releases](https://github.com/AAL-TNRP-TRIBA/SABA/releases)** for Linux, Windows and Android will be posted here as soon as final builds upload. Every file carries a SHA256 checksum beside it, and the release is also linked from [nimbusrecomp.org](https://nimbusrecomp.org/).

Optional HD asset packs for all three SABA games are hosted on [nimbusrecomp.org](https://nimbusrecomp.org/#hd-packs): leave the ZIP zipped and link it from YOUR FILES in the launcher.

You need your own game files (USA versions). The app finds them with Find My Files. SABA includes no game files, no ROMs and no BIOS files.

## Sibling projects from TNRP

SABA's bigger sibling, [The Nimbus Recompilation Project](https://github.com/thebabyhippo303/nimbus-recompilation-project), holds sixteen native ports from four consoles in one app, with online crossplay across Linux, Windows and Android. Dragon Ball remains the heart of TNRP.

Alongside SABA, the standalone GBA family from AAL and TNRP includes:

* **[TriBA](https://github.com/AAL-TNRP-TRIBA/TriBA)**: The Legend of Zelda: Four Swords, A Link to the Past (GBA) and The Minish Cap.
* **[KirBA](https://github.com/AAL-TNRP-TRIBA/KirBA)**: Kirby & The Amazing Mirror and Kirby: Nightmare in Dream Land.

> **Legal notice:** SABA includes only the native runtime. It includes no copyrighted game assets, ROMs or BIOS files. You need to supply your own legally dumped game files. SABA is a fan project and is not affiliated with or endorsed by SEGA or Sonic Team.
