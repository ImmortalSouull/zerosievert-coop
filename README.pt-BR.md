<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="zerosievert-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/zerosievert-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/zerosievert-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-ZERO%20Sievert-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/zerosievert/mods/253"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Português (BR)** · [简体中文](README.zh-CN.md)

Um mod não oficial que adiciona ao **ZERO Sievert** um modo cooperativo para **até 8 jogadores**: incursões
conjuntas pela Steam ou por IP, um mundo compartilhado, ser derrubado e reviver os companheiros, configurações de
dificuldade ampliadas.

> O mod foi feito com IA (Claude) a partir do projeto de um jogador. Ele não tem ligação com os desenvolvedores do
> jogo (CABO Studio / Modern Wolf). Nenhum arquivo do jogo é guardado ou distribuído aqui: cada versão traz um patch
> e um instalador aplicados à sua própria cópia do jogo.

> **ZERO Sievert agora tem co-op oficial.** Desde a atualização 1.5 "Nuclear Winter", o jogo tem seu próprio co-op online para até 4 jogadores, criado a partir de quatro mods co-op da comunidade, entre eles este. Os desenvolvedores convidaram os modders, e o autor deste mod está nos créditos do jogo (Online Co-Op Support) e no [anúncio da 1.5 na Steam](https://store.steampowered.com/news/app/1782120). Obrigado, CABO Studio! No ZERO Sievert 1.5 ou mais recente, jogue o co-op oficial; este mod é para a versão 1.4.13 do jogo.

**Versão atual: v2.1.6** — baixe em [Releases](../../releases). As notas de cada versão (novidades, correções,
bugs conhecidos) estão em [docs/releases](docs/releases).

## Recursos
- Um botão "Cooperativo" no menu principal e no menu de pausa (ou F7): jogue pela Steam (convide até 7 amigos) ou por IP.
- Incursões conjuntas: uma zona de reunião com contagem regressiva ao lado do trem do anfitrião — quem estiver nela
  vai junto; os outros entram depois na incursão em andamento (de trem ou pelo painel). Nunca duas incursões separadas.
- Modo esquadrão (opção do anfitrião, F7 → Configurações): o trem do anfitrião leva todos do bunker e só o
  anfitrião inicia incursões — uma missão para o grupo todo.
- O mesmo mapa para todos; inimigos, tiros, granadas, corpos, saque, itens largados, portas, hora do dia, clima e
  emissões são sincronizados. A nova IA inimiga (jogo 1.4) vê, ouve e combate cada jogador.
- O bunker como saguão: os jogadores se veem nas bases e "Visitar" mostra o bunker de um amigo (módulos e
  bancadas), enquanto seu estoque, seus itens e seu save continuam seus.
- Derrubado em vez de morto e reviver: escolha o item pelo ícone (nenhum / bandagem / kit médico) com a vida e os
  segundos embaixo.
- [X] entrega um item a um companheiro, na incursão e no bunker; troca entre jogadores (U), equipamento de um
  companheiro (I).
- A sessão continua quando o anfitrião sai: outro jogador assume. Volta à sessão depois de um travamento.
- Chat de voz por proximidade e um rádio com canais; chat de texto (Enter) e uma roda de comandos (Z).
- Painel do grupo, extração em grupo com resumo, modo espectador após a morte definitiva, rastejar e arrastar um
  companheiro derrubado.
- Progresso de missões compartilhado com a recompensa dividida pelo trabalho, tarefas de grupo com o barman,
  eventos nas incursões, uma arena no bunker, saque pessoal e fogo amigo como opções, aparência sincronizada.
- Gerenciamento do saguão (expulsar, amigos / convite / público), lista de partidas abertas e de amigos hospedando,
  verificação de mods e arquivos.
- Backups de saves, personagens cooperativos separados, atualização com um clique, "Coletar logs", modo streamer,
  um tutorial cooperativo.
- Marcadores com o botão do meio do mouse, companheiros no mapa do PDA.
- XP, missões e reputação vão para quem fez o abate.
- Animações, lanternas, lasers e sons dos companheiros são vistos e ouvidos.
- Se o anfitrião extrair, o próximo jogador assume o mundo da incursão; após perder a conexão o mod reconecta sozinho.
- Equilíbrio de grupo: mais inimigos (e, se quiser, mais fortes) para cada jogador extra.
- Sem limite de 60 FPS: imagem suave na taxa do seu monitor, com a mesma velocidade de jogo.
- O mod fala todos os idiomas do jogo (13) e segue o idioma escolhido no jogo.
- Interface cooperativa no estilo do jogo; suporte a controle; verificação de atualizações do mod.
- Teclas do mod (voz, roda de comandos, troca, equipamento do colega) remapeáveis e porta UDP configurável; entrar com `IP:porta`.

## Instalação
1. É preciso ter o ZERO Sievert 1.4.13 com a atualização de 25 de novembro de 2026. Feche o jogo. Na 1.5 e mais
   novas o instalador não altera nada e avisa: nelas, jogue o co-op oficial.
2. Baixe `ZS-Coop-v<versão>.zip` da [versão](../../releases/latest) mais recente, descompacte e execute
   `install.bat` — ele encontra o jogo sozinho, faz um backup e aplica o patch na sua própria cópia do jogo.
3. Desinstalar: `uninstall.bat` ou Steam → "Verificar integridade dos arquivos do jogo".
4. No jogo: "Cooperativo" no menu principal (ou F7). Todos precisam usar a mesma versão do mod.

Instruções completas: `README.txt` no arquivo da versão.

## Licença
© 2026 ImmortalSouull. Todos os direitos reservados — este mod **não é de código aberto**. Ele só é publicado aqui no GitHub e no [Nexus Mods](https://www.nexusmods.com/zerosievert/mods/253). Você pode jogá-lo, mostrá-lo em vídeos e lives (cite o mod, o autor ImmortalSouull e a página de onde baixou, com link) e adicioná-lo a Nexus Collections. Reenvios, versões modificadas, traduções e reaproveitamento do código precisam da minha permissão — Discord: **immortal_souul**. Termos completos: [LICENSE](LICENSE); partes de terceiros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
