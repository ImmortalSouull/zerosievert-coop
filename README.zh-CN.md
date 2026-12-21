<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="zerosievert-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/zerosievert-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/zerosievert-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-ZERO%20Sievert-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/zerosievert/mods/253"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · **简体中文**

一个非官方模组，为 **ZERO Sievert** 加入**最多 8 人**的合作模式：通过 Steam 或 IP 一起突袭、共享世界、
倒地与救援队友、更丰富的难度设置。

> 本模组由 AI（Claude）按照一位玩家的设计制作，与游戏开发者（CABO Studio / Modern Wolf）无关。这里不存放、
> 不分发任何游戏文件：每个版本只包含补丁和安装程序，作用于你自己的游戏副本。

> **ZERO Sievert 现已加入官方联机合作。** 自 1.5「Nuclear Winter」更新起，游戏自带最多 4 人的在线合作模式，它由四个社区联机模组融合而成，本模组便是其中之一。开发者邀请了各位模组作者，本模组作者已列入游戏制作人员名单（Online Co-Op Support）以及 [Steam 上的 1.5 更新公告](https://store.steampowered.com/news/app/1782120)。感谢 CABO Studio！ZERO Sievert 1.5 及更新版本请使用官方合作模式；本模组适用于游戏版本 1.4.13。

**当前版本：v2.1.6** — 在 [Releases](../../releases) 下载。每个版本的说明（新内容、修复、已知问题）见
[docs/releases](docs/releases)。

## 功能
- 主菜单和暂停菜单中的“合作”按钮（或 F7）：通过 Steam 游玩（最多邀请 7 位好友）或通过 IP 连接。
- 共同突袭：房主的列车旁有带倒计时的集合区——站在里面的人一起出发；其他人之后可以加入正在进行的突袭（乘列车或通过面板）。
  不会出现两场分开的突袭。
- 小队模式（房主选项，F7 → 设置）：房主的列车带走地堡里的所有人，只有房主能开始突袭——全队一个任务。
- 所有人的地图相同；敌人、射击、手雷、尸体、战利品、掉落物、门、时间、天气和辐射风暴都会同步。新版敌人 AI（游戏 1.4）
  能看到、听到并攻击每一位玩家。
- 地堡即大厅：玩家能在各自的基地里看到彼此，“拜访”可以查看好友的地堡（模块和工作台），而你的仓库、物品和存档仍然是你自己的。
- 倒地而不是死亡，可以救援：按图标选择物品（无 / 绷带 / 医疗包），下方显示生命值和秒数。
- [X] 把物品交给队友（突袭中和地堡里都可以）；玩家之间交易（U），查看队友装备（I）。
- 房主离开后会话不会结束：由另一位玩家接管。游戏崩溃后可以回到会话。
- 近距离语音和带频道的无线电；文字聊天（Enter）和指令轮盘（Z）。
- 队伍面板、带突袭总结的集体撤离、最终死亡后观战、爬行以及拖拽倒地的队友。
- 共享任务进度，奖励按贡献分配；酒保处的小队任务、突袭事件、地堡竞技场、个人战利品与友军伤害设置、外观同步。
- 大厅管理（踢出、好友 / 邀请 / 公开）、开放房间和正在开房的好友列表、模组与文件检查。
- 存档备份、独立的合作角色、一键更新、“收集日志”、主播模式、合作教程。
- 鼠标中键标记，队友显示在 PDA 地图上。
- 经验、任务和声望归击杀者所有。
- 能看到并听到队友的动画、手电、激光和声音。
- 房主撤离后，下一位玩家接管突袭世界；断线后模组会自动重连。
- 队伍平衡：每多一名玩家，敌人更多（也可选择更强）。
- 没有 60 FPS 上限：按显示器刷新率流畅显示，游戏速度不变。
- 模组支持游戏的全部 13 种语言，并跟随游戏中设置的语言。
- 游戏风格的合作界面；支持手柄；模组更新检查。
- 模组按键（语音、指令轮盘、交易、查看队友装备）可自定义，UDP 端口可设置；可用 `IP:端口` 加入。

## 安装
1. 需要 ZERO Sievert 1.4.13 及 2026 年 11 月 25 日的更新。关闭游戏。在 1.5 及更新版本上安装程序不会做任何更改并会提示：
   请使用游戏的官方合作模式。
2. 从最新的 [发布页](../../releases/latest) 下载 `ZS-Coop-v<版本>.zip`，解压后运行 `install.bat`——它会自动找到游戏、
   创建备份，并为你自己的游戏副本打补丁。
3. 卸载：运行 `uninstall.bat`，或在 Steam 中“验证游戏文件的完整性”。
4. 游戏中：主菜单的“合作”（或 F7）。所有人必须使用相同的模组版本。

完整说明：发布压缩包中的 `README.txt`。

## 许可
© 2026 ImmortalSouull。保留所有权利——本模组**不是开源的**。它只发布在 GitHub 和 [Nexus Mods](https://www.nexusmods.com/zerosievert/mods/253)。你可以游玩、在视频和直播中展示（注明模组名、作者 ImmortalSouull 以及下载页面并附链接），也可以加入 Nexus Collections。重新上传、修改版本、翻译和复用代码需要我的许可——Discord：**immortal_souul**。完整条款：[LICENSE](LICENSE)；第三方部分：[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。
