<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="zerosievert-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/zerosievert-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/zerosievert-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-ZERO%20Sievert-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/zerosievert/mods/253"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · **Polski** · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

Nieoficjalny mod, który dodaje do **ZERO Sievert** tryb kooperacji dla **maksymalnie 8 graczy**: wspólne rajdy
przez Steam lub przez IP, wspólny świat, powalenie i podnoszenie towarzyszy, rozszerzone ustawienia trudności.

> Mod został zrobiony przy pomocy AI (Claude) według projektu gracza. Nie jest powiązany z twórcami gry
> (CABO Studio / Modern Wolf). Pliki gry nie są tu przechowywane ani rozpowszechniane: wydanie zawiera łatkę
> i instalator, które modyfikują Twoją własną kopię gry.
>
> Tłumaczenie przygotowane przy pomocy AI — jeśli coś brzmi dziwnie, daj znać.

> **ZERO Sievert ma teraz oficjalny co-op.** Od aktualizacji 1.5 „Nuclear Winter” gra ma własny co-op online do 4 graczy, zbudowany z czterech społecznościowych modów co-op, w tym z tego. Twórcy zaprosili modderów, a autor tego moda jest w napisach gry (Online Co-Op Support) i w [zapowiedzi 1.5 na Steamie](https://store.steampowered.com/news/app/1782120). Dziękujemy, CABO Studio! Na ZERO Sievert 1.5 i nowszym grajcie w oficjalny co-op; ten mod jest dla wersji gry 1.4.13.

**Aktualna wersja: v2.1.6** — do pobrania w sekcji [Releases](../../releases). Opisy wszystkich wersji
(nowości, poprawki, znane błędy) są w [docs/releases](docs/releases).

## Możliwości
- Przycisk „Kooperacja” w menu głównym i menu pauzy (lub F7): gra przez Steam (zaproszenie do 7 znajomych)
  lub przez IP.
- Wspólne rajdy: wzdłuż pociągu hosta pojawia się strefa z odliczaniem — kto stoi w strefie, jedzie razem;
  pozostali dołączają do trwającego rajdu później (pociągiem lub z panelu). Nigdy dwa osobne rajdy.
- Tryb oddziału (opcja hosta, F7 → Ustawienia): pociąg hosta zabiera wszystkich z bunkra, a rajdy zaczyna tylko
  host — jedna misja dla całej grupy.
- Ta sama mapa dla wszystkich; wrogowie, strzały, granaty, ciała, łup na żywo, wyrzucone przedmioty, drzwi,
  pora dnia, pogoda i emisje są zsynchronizowane. Nowa SI wrogów (gra 1.4) widzi, słyszy i atakuje każdego
  gracza.
- Bunkier jako lobby: gracze widzą się nawzajem w swoich bunkrach, a „Odwiedź” pokazuje bunkier znajomego
  (jego moduły i stanowiska), przy czym Twój schowek, przedmioty i zapis pozostają Twoje. Pogoda w bunkrze
  jest taka jak u hosta.
- Powalenie zamiast śmierci i podnoszenie towarzysza: wybór przedmiotu ikoną (bez przedmiotów / bandaż /
  apteczka) z podpisem, ile HP i sekund.
- [X] — przekaż przedmiot towarzyszowi, na rajdzie i w bunkrze; wymiana między graczami (U), wyposażenie
  towarzysza (I).
- Sesja przetrwa wyjście hosta: przejmuje ją inny gracz. Powrót do sesji po awarii.
- Czat głosowy z bliska i krótkofalówka z kanałami; czat tekstowy (Enter) i koło komend (Z).
- Panel grupy, wspólna ewakuacja z podsumowaniem rajdu, obserwowanie po ostatecznej śmierci, czołganie
  i ciągnięcie rannego.
- Wspólny postęp zadań z podziałem nagrody według pracy, zadania grupowe u barmana, wydarzenia w rajdzie, arena
  w bunkrze, ustawienia osobnego łupu i ognia sojuszniczego, wygląd widoczny dla towarzyszy.
- Zarządzanie lobby (usuń gracza, znajomi / zaproszenie / publiczne), lista otwartych gier i znajomych, sprawdzanie modów.
- Kopie zapasowe zapisów, osobne postacie co-op, aktualizacja jednym kliknięciem, „Zbierz logi”, tryb streamera,
  samouczek co-op.
- Znaczniki środkowym przyciskiem myszy (drugie kliknięcie w to samo miejsce usuwa Twój znacznik), towarzysze
  na mapie PDA.
- Doświadczenie, zadania i reputacja trafiają do tego, kto zabił.
- Animacje, latarki, lasery i dźwięki towarzyszy są widoczne i słyszalne.
- Gdy host się ewakuuje, świat rajdu przejmuje następny gracz i nadal można do niego dołączyć; po zerwaniu
  połączenia mod sam łączy się ponownie.
- Balans dla grupy: więcej wrogów i (opcjonalnie) więcej zdrowia wrogów za każdego dodatkowego gracza.
- Bez limitu 60 FPS: płynny obraz z częstotliwością monitora przy tej samej prędkości gry.
- Mod mówi w każdym języku gry (13) i sam przełącza się za językiem ustawionym w grze.
- Interfejs kooperacji w stylu gry; obsługa pada w menu kooperacji i przy podnoszeniu; sprawdzanie
  aktualizacji moda.
- Klawisze moda (głos, koło komend, wymiana, wyposażenie towarzysza) można zmienić, port UDP też; dołączanie przez `IP:port`.

## Instalacja
1. Wymagane ZERO Sievert 1.4.13 z aktualizacją z 25 listopada 2026. Zamknij grę. Na 1.5 i nowszych instalator
   niczego nie zmienia i o tym informuje: tam graj w oficjalną kooperację.
2. Pobierz `ZS-Coop-v<wersja>.zip` z najnowszego [wydania](../../releases/latest), rozpakuj i uruchom
   `install.bat` — sam znajdzie grę, zrobi kopię zapasową i nałoży łatkę na Twoją kopię gry.
3. Odinstalowanie: `uninstall.bat` lub Steam → „Zweryfikuj spójność plików gry”.
4. W grze: „Kooperacja” w menu głównym (lub F7). Wszyscy gracze muszą mieć tę samą wersję moda. Wersja moda
   jest widoczna w rogu menu głównego.

Pełna instrukcja: `README.txt` w archiwum wydania (sekcja POLSKI).

## Licencja
© 2026 ImmortalSouull. Wszelkie prawa zastrzeżone — ten mod **nie jest open source**. Publikuję go tylko tutaj, na GitHubie, i na [Nexus Mods](https://www.nexusmods.com/zerosievert/mods/253). Możesz w niego grać, pokazywać go w filmach i na streamach (podając nazwę moda, autora ImmortalSouull i link do strony, z której go pobrano) oraz dodawać go do kolekcji Nexus. Ponowne wrzucanie, zmienione wersje, tłumaczenia i używanie kodu wymagają mojej zgody — Discord: **immortal_souul**. Pełne warunki: [LICENSE](LICENSE); komponenty innych autorów: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
