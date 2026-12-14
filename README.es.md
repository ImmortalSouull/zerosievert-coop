<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="zerosievert-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/zerosievert-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/zerosievert-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-ZERO%20Sievert-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/zerosievert/mods/253"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · **Español** · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

Un mod no oficial que añade a **ZERO Sievert** un modo cooperativo para **hasta 8 jugadores**: incursiones
conjuntas por Steam o por IP, un mundo compartido, caer derribado y reanimar a los compañeros, ajustes de
dificultad ampliados.

> El mod se hizo con IA (Claude) según el diseño de un jugador. No está afiliado a los desarrolladores del juego
> (CABO Studio / Modern Wolf). Aquí no se guardan ni se distribuyen archivos del juego: cada versión contiene un
> parche y un instalador que se aplican a tu propia copia del juego.

> **ZERO Sievert ya tiene cooperativo oficial.** Desde la actualización 1.5 «Nuclear Winter», el juego tiene su propio cooperativo en línea para hasta 4 jugadores, creado a partir de cuatro mods cooperativos de la comunidad, entre ellos este. Los desarrolladores invitaron a los modders, y el autor de este mod aparece en los créditos del juego (Online Co-Op Support) y en el [anuncio de la 1.5 en Steam](https://store.steampowered.com/news/app/1782120). ¡Gracias, CABO Studio! En ZERO Sievert 1.5 o posterior, jugad el cooperativo oficial; este mod es para la versión 1.4.13 del juego.

**Versión actual: v2.1.5** — descárgala en [Releases](../../releases). Las notas de cada versión (novedades,
correcciones, errores conocidos) están en [docs/releases](docs/releases).

## Funciones
- Un botón «Cooperativo» en el menú principal y en el de pausa (o F7): juega por Steam (invita hasta 7 amigos) o por IP.
- Incursiones conjuntas: una zona de reunión con cuenta atrás junto al tren del anfitrión — quien esté dentro va
  también; los demás se unen después a la incursión en curso (en tren o desde el panel). Nunca dos incursiones separadas.
- Modo escuadra (opción del anfitrión, F7 → Ajustes): el tren del anfitrión se lleva a todos los del búnker y solo
  el anfitrión inicia incursiones — una misión para todo el grupo.
- El mismo mapa para todos; enemigos, disparos, granadas, cadáveres, botín, objetos tirados, puertas, hora del día,
  clima y emisiones están sincronizados. La nueva IA enemiga (juego 1.4) ve, oye y lucha contra cada jugador.
- El búnker como sala: los jugadores se ven en sus bases y «Visitar» muestra el búnker de un amigo (sus módulos y
  bancos), mientras tu alijo, tus objetos y tu partida siguen siendo tuyos.
- Derribado en lugar de muerto y reanimación: elige el objeto por su icono (ninguno / venda / botiquín) con la vida
  y los segundos debajo.
- [X] da un objeto a un compañero, en la incursión y en el búnker; comercio entre jugadores (U), equipo de un
  compañero (I).
- La sesión sobrevive a la salida del anfitrión: otro jugador la toma. Vuelta a la sesión tras un cierre inesperado.
- Chat de voz por proximidad y una radio con canales; chat de texto (Enter) y una rueda de órdenes (Z).
- Panel de grupo, extracción en grupo con resumen, modo espectador tras la muerte definitiva, arrastrarse y
  arrastrar a un compañero derribado.
- Progreso de misiones compartido con la recompensa repartida según el trabajo, encargos de grupo con el camarero,
  eventos en las incursiones, una arena en el búnker, botín personal y fuego amigo como ajustes, apariencia sincronizada.
- Gestión de la sala (expulsar, amigos / invitación / pública), lista de partidas abiertas y de amigos que alojan,
  comprobación de mods y archivos.
- Copias de seguridad, personajes cooperativos aparte, actualización con un clic, «Recoger registros», modo
  streamer, un tutorial cooperativo.
- Marcadores con el botón central del ratón, compañeros en el mapa del PDA.
- La experiencia, las misiones y la reputación van para quien hizo la baja.
- Se ven y se oyen las animaciones, linternas, láseres y sonidos de los compañeros.
- Si el anfitrión extrae, el siguiente jugador toma el mundo de la incursión; tras perder la conexión el mod se
  reconecta solo.
- Equilibrio de grupo: más enemigos (y, si quieres, más duros) por cada jugador extra.
- Sin límite de 60 FPS: imagen fluida a la frecuencia de tu monitor con la misma velocidad de juego.
- El mod habla todos los idiomas del juego (13) y sigue el idioma elegido en el juego.
- Interfaz cooperativa al estilo del juego; compatible con mando; comprobación de actualizaciones del mod.
- Teclas del mod (voz, rueda de órdenes, comercio, equipo del compañero) reasignables y puerto UDP configurable; unirse con `IP:puerto`.

## Instalación
1. Hace falta ZERO Sievert 1.4.13 con la actualización del 25 de noviembre de 2026. Cierra el juego. En la 1.5 y
   posteriores el instalador no cambia nada y lo avisa: ahí juega el cooperativo oficial.
2. Descarga `ZS-Coop-v<versión>.zip` de la última [versión](../../releases/latest), descomprímelo y ejecuta
   `install.bat` — encuentra el juego solo, hace una copia de seguridad y parchea tu propia copia del juego.
3. Desinstalar: `uninstall.bat` o Steam → «Verificar la integridad de los archivos del juego».
4. En el juego: «Cooperativo» en el menú principal (o F7). Todos deben usar la misma versión del mod.

Instrucciones completas: `README.txt` en el archivo de la versión.

## Licencia
© 2026 ImmortalSouull. Todos los derechos reservados — este mod **no es de código abierto**. Solo se publica aquí en GitHub y en [Nexus Mods](https://www.nexusmods.com/zerosievert/mods/253). Puedes jugarlo, mostrarlo en vídeos y directos (indica el mod, su autor ImmortalSouull y la página de donde lo descargaste, con enlace) y añadirlo a Nexus Collections. Volver a subirlo, versiones modificadas, traducciones y reutilizar el código requieren mi permiso — Discord: **immortal_souul**. Condiciones completas: [LICENSE](LICENSE); partes de terceros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
