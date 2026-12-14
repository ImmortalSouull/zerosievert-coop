<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="zerosievert-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/zerosievert-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/zerosievert-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-ZERO%20Sievert-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/zerosievert/mods/253"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · **Deutsch** · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

Eine inoffizielle Mod, die **ZERO Sievert** einen Koop-Modus für **bis zu 8 Spieler** hinzufügt: gemeinsame Raids
über Steam oder per IP, eine gemeinsame Welt, Niederschlagen und Wiederbeleben von Mitspielern, erweiterte
Schwierigkeitseinstellungen.

> Die Mod wurde mit KI (Claude) nach dem Entwurf eines Spielers erstellt. Sie steht in keiner Verbindung zu den
> Entwicklern des Spiels (CABO Studio / Modern Wolf). Hier werden keine Spieldateien gespeichert oder verbreitet:
> Ein Release enthält einen Patch und einen Installer, die auf deine eigene Kopie des Spiels angewendet werden.

> **ZERO Sievert hat jetzt offiziellen Koop.** Seit dem Update 1.5 „Nuclear Winter“ hat das Spiel einen eigenen Online-Koop für bis zu 4 Spieler, entstanden aus vier Koop-Mods der Community, darunter diese. Die Entwickler haben die Modder eingeladen, und der Autor dieser Mod steht in den Credits des Spiels (Online Co-Op Support) und in der [1.5-Ankündigung auf Steam](https://store.steampowered.com/news/app/1782120). Danke, CABO Studio! Auf ZERO Sievert 1.5 und neuer spielt den offiziellen Koop; diese Mod ist für die Spielversion 1.4.13.

**Aktuelle Version: v2.1.5** — Download unter [Releases](../../releases). Hinweise zu jeder Version (Neues,
Fehlerbehebungen, bekannte Fehler) findest du in [docs/releases](docs/releases).

## Funktionen
- Ein „Koop“-Knopf im Hauptmenü und im Pausenmenü (oder F7): über Steam spielen (bis zu 7 Freunde einladen) oder per IP.
- Gemeinsame Raids: eine Sammelzone mit Countdown am Zug des Hosts — wer darin steht, fährt mit; die anderen
  steigen später in den laufenden Raid ein (per Zug oder über das Panel). Nie zwei getrennte Raids.
- Trupp-Modus (Host-Option, F7 → Einstellungen): Der Zug des Hosts nimmt alle im Bunker mit, und nur der Host
  startet Raids — eine Mission für die ganze Gruppe.
- Dieselbe Karte für alle; Gegner, Schüsse, Granaten, Leichen, Beute, fallengelassene Gegenstände, Türen,
  Tageszeit, Wetter und Emissionen werden synchronisiert. Die neue Gegner-KI (Spiel 1.4) sieht, hört und
  bekämpft jeden Spieler.
- Der Bunker als Lobby: Spieler sehen sich gegenseitig in ihren Hubs, und „Besuchen“ zeigt den Bunker eines
  Freundes (seine Module und Werkbänke), während dein Lager, deine Gegenstände und dein Spielstand deine bleiben.
- Niedergeschlagen statt tot und Wiederbeleben: den Gegenstand per Symbol wählen (keiner / Verband / Medkit),
  darunter HP und Sekunden.
- [X] gibt einem Mitspieler einen Gegenstand, im Raid und im Bunker; Handel zwischen Spielern (U), Ausrüstung
  eines Mitspielers (I).
- Die Sitzung übersteht den Abgang des Hosts: Ein anderer Spieler übernimmt. Nach einem Absturz zurück in die Sitzung.
- Sprachchat in der Nähe und ein Funkgerät mit Kanälen; Textchat (Enter) und ein Befehlsrad (Z).
- Gruppenpanel, gemeinsame Extraktion mit Raid-Zusammenfassung, Zuschauen nach dem endgültigen Tod, Kriechen und
  Ziehen eines niedergeschlagenen Mitspielers.
- Gemeinsamer Quest-Fortschritt mit nach Arbeit aufgeteilter Belohnung, Gruppenaufträge beim Barkeeper,
  Raid-Ereignisse, eine Arena im Bunker, persönliche Beute und Friendly Fire als Einstellungen, Aussehen wird
  synchronisiert.
- Lobby-Verwaltung (Kick, Freunde / Einladung / öffentlich), Liste offener Spiele und hostender Freunde, Mod-/Dateiprüfung.
- Spielstand-Backups, eigene Koop-Charaktere, Update mit einem Klick, „Logs sammeln“, Streamer-Modus, ein Koop-Tutorial.
- Ping-Markierungen mit der mittleren Maustaste, Mitspieler auf der PDA-Karte.
- EP, Quests und Ruf gehen an den, der den Kill gemacht hat.
- Animationen, Taschenlampen, Laser und Geräusche der Mitspieler sind sicht- und hörbar.
- Wenn der Host extrahiert, übernimmt der nächste Spieler die Welt des Raids; nach einem Verbindungsabbruch
  verbindet sich die Mod selbst neu.
- Gruppenbalance: mehr (und optional härtere) Gegner für jeden zusätzlichen Spieler.
- Keine 60-FPS-Grenze: flüssiges Bild mit der Bildwiederholrate deines Monitors bei unveränderter Spielgeschwindigkeit.
- Die Mod spricht jede Sprache des Spiels (13) und folgt der im Spiel eingestellten Sprache.
- Koop-Oberfläche im Stil des Spiels; Gamepad-Unterstützung; Update-Prüfung der Mod.
- Mod-Tasten (Sprachchat, Befehlsrad, Handel, Ausrüstung des Teamkameraden) frei belegbar, UDP-Port einstellbar; Beitreten per `IP:Port`.

## Installation
1. Benötigt wird ZERO Sievert 1.4.13 mit dem Update vom 25. November 2026. Schließe das Spiel. Ab 1.5 ändert der
   Installer nichts und sagt das auch: Spiel dort den offiziellen Koop-Modus.
2. Lade `ZS-Coop-v<version>.zip` aus dem neuesten [Release](../../releases/latest), entpacke es und starte
   `install.bat` — es findet das Spiel selbst, legt ein Backup an und patcht deine eigene Kopie des Spiels.
3. Deinstallieren: `uninstall.bat` oder Steam → „Dateien auf Fehler überprüfen“.
4. Im Spiel: „Koop“ im Hauptmenü (oder F7). Alle müssen dieselbe Mod-Version nutzen.

Vollständige Anleitung: `README.txt` im Release-Archiv.

## Lizenz
© 2026 ImmortalSouull. Alle Rechte vorbehalten — diese Mod ist **nicht Open Source**. Sie wird nur hier auf GitHub und auf [Nexus Mods](https://www.nexusmods.com/zerosievert/mods/253) veröffentlicht. Du darfst sie spielen, in Videos und Streams zeigen (nenne die Mod, ihren Autor ImmortalSouull und die Seite, von der du sie geladen hast, mit Link) und sie zu Nexus Collections hinzufügen. Neu-Uploads, veränderte Versionen, Übersetzungen und die Wiederverwendung des Codes brauchen meine Erlaubnis — Discord: **immortal_souul**. Vollständige Bedingungen: [LICENSE](LICENSE); Teile Dritter: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
