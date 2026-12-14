<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="zerosievert-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/zerosievert-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/zerosievert-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-ZERO%20Sievert-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/zerosievert/mods/253"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

**English** · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

An unofficial mod that adds co-op for **up to 8 players** to **ZERO Sievert**: joint raids via Steam or by
IP, a shared world, getting downed and reviving teammates, extended difficulty settings.

> The mod was made with AI (Claude) to the player's design. It is not affiliated with the game's developers
> (CABO Studio / Modern Wolf). No game files are stored or distributed here: a release contains a patch and
> an installer that are applied to your own copy of the game.

> **ZERO Sievert now has official co-op.** Since update 1.5 "Nuclear Winter" the game has its own online co-op for up to 4 players, built from four community co-op mods, this one among them. The developers invited the modders, and the author of this mod is in the game's "Online Co-Op Support" credits and in the [1.5 announcement on Steam](https://store.steampowered.com/news/app/1782120). Thank you, CABO Studio! On ZERO Sievert 1.5 and newer, play the official co-op; this mod is for game version 1.4.13.

**Current version: v2.1.5** — download it from [Releases](../../releases). Notes for every version (what's
new, fixes, known bugs) are in [docs/releases](docs/releases).

## Features
- A "Co-op" button in the main menu and pause menu (or F7): play via Steam (invite up to 7 friends) or by IP.
- Joint raids: a gathering zone with a countdown along the host's train — whoever stands in it goes along;
  the others join the running raid later (by train or from the panel). Never two separate raids.
- Squad mode (host option, F7 → Settings): the host's train takes everyone in the bunker, and only the host starts
  raids — one mission for the whole group.
- Identical map for everybody; enemies, shots, grenades, corpses, live loot, dropped items, doors,
  time of day, weather and emissions are synchronized. The new enemy AI (game 1.4) sees, hears and fights
  every player.
- The bunker as a lobby: players see each other in their hubs, and "Visit" shows a friend's bunker (their
  modules and benches) while your stash, items and save stay yours. The bunker's weather is the host's.
- Down instead of death and reviving teammates: pick the item by its icon (no items / bandage / medkit)
  with the HP and seconds shown under it.
- [X] gives an item to a teammate, in a raid and in the bunker; trading between players (U), a teammate's gear (I).
- The session survives the host leaving: another player takes it over. Back into the session after a crash.
- Proximity voice chat and a radio item with channels; text chat (Enter) and a command wheel (Z).
- Group panel, group extraction with a raid summary, spectating after the final death, crawling and dragging
  a downed teammate.
- Shared quest progress with the reward split by work, group tasks at the barman, raid events, an arena in the
  bunker, personal loot and friendly fire settings, appearance synced to teammates.
- Lobby management (kick, friends / invite / public), a list of open games and friends hosting, mod/file check.
- Save backups, separate co-op characters, one-click update, "Collect logs", streamer mode, a co-op tutorial.
- Ping markers with the middle mouse button (a second click on the same spot removes yours), teammates on the
  PDA map.
- XP, quests and reputation go to whoever made the kill.
- Teammates' animations, flashlights, lasers and sounds are visible/audible.
- If the host extracts, the next player takes the raid's world over and others can still join that raid;
  after a connection drop the mod reconnects by itself.
- Group balance: more enemies and (optionally) tougher enemies for every extra player.
- No 60 FPS cap: smooth picture at your monitor's refresh rate with unchanged game speed.
- The mod speaks every language of the game (13) and follows the language set in the game.
- Co-op interface in the game's style; gamepad support in the co-op menu and when reviving; mod update check.
- Rebindable mod keys (voice, command wheel, trade, teammate's gear) and a configurable UDP port; join by `IP:port`.

## Installation
1. ZERO Sievert 1.4.13 with the 25 November 2026 update is required. Close the game. On 1.5 and newer the installer
   changes nothing and tells you so: play the official co-op there.
2. Download `ZS-Coop-v<version>.zip` from the latest [release](../../releases/latest), unpack it and run
   `install.bat` — it finds the game by itself, makes a backup and patches your own copy of the game.
3. Uninstall: `uninstall.bat` or Steam → "Verify integrity of game files".
4. In game: "Co-op" in the main menu (or F7). Everybody must use the same mod version. The main menu shows the
   mod version in its corner.

Full instructions: `README.txt` in the release archive.

## License
© 2026 ImmortalSouull. All rights reserved — this mod is **not open source**. It is published only here on GitHub and on [Nexus Mods](https://www.nexusmods.com/zerosievert/mods/253). You may play it, show it in videos and streams (name the mod, its author ImmortalSouull and the page you downloaded it from, with a link) and add it to Nexus Collections. Re-uploads, modified versions, translations and reusing the code need my permission — Discord: **immortal_souul**. Full terms: [LICENSE](LICENSE); third-party parts: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
