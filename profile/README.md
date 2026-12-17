<div align="center">

# OpenFisherCommunity 渔猎社区

**俄罗斯钓鱼 4（RF4）本地模拟器、联机工具与社区 Mod**

[简体中文](#从哪里开始) · [English](#english)

[下载 RF4 Hub](https://github.com/OpenFisherCommunity/RF4_HUB/releases/latest) · [下载服务端完整包](https://github.com/OpenFisherCommunity/rf4_server_simulator/releases/latest) · [浏览社区 Mod](https://github.com/OpenFisherCommunity/OFCM/tree/main/community-mods) · [在线文档](https://openfishercommunity.github.io/rf4_server_simulator/)

</div>

## 从哪里开始

我们是一起做 RF4 本地模拟器的玩家、开发者和 Mod 作者。你可以在自己的电脑上配竿、找鱼、收集奖杯，也可以和朋友在可信局域网里联机，或为离线环境制作一片新水域。

请自备 **RF4 4.0.25034** 客户端。第一次在 Windows 上玩，在 **Hub** 和**服务端完整包**中任选一个即可。

| 我想做什么 | 从这里开始 |
| --- | --- |
| 用同一份游戏资源分别玩纯净版和 Mod 版 | 下载 [RF4 Hub](https://github.com/OpenFisherCommunity/RF4_HUB) 的 `-win-x64.zip` 便携包。导入游戏，新建环境，进度和配置分开保存。[使用指南](https://github.com/OpenFisherCommunity/RF4_HUB/blob/main/docs/guide.md) |
| 直接开一套本地服务，或和朋友联机 | 下载 [rf4_server_simulator](https://github.com/OpenFisherCommunity/rf4_server_simulator) 的 `-windows-amd64.zip` 完整包。服主运行 `启动服务器.cmd`，玩家运行 `加入服务器.cmd`。[快速开始](https://github.com/OpenFisherCommunity/rf4_server_simulator#快速开始) |
| 加入已有的局域网游戏或排查连接 | 完整包已带 [OFCL](https://github.com/OpenFisherCommunity/OFCL)。用服主提供的地址和玩家账号登录，连接失败时运行「连接诊断」。加入者无需另开服务。 |
| 制作地图、鱼种、钓具或商店 | 从 [OFCM SDK](https://github.com/OpenFisherCommunity/OFCM/blob/main/docs/SDK.md) 创建第一个包，参考[示例](https://github.com/OpenFisherCommunity/OFCM/tree/main/client/samples)，再向[社区名录](https://github.com/OpenFisherCommunity/OFCM/tree/main/community-mods)提交作品。 |

## 给社区地图搭配鱼种和装备

以社区名录中的「威海 · 青屿湾」为例，独立水域需要客户端和服务端都支持 **OFCM 0.9.0**。在 Hub 里选择地图并点「检查并预览」，先看缺少哪些前置、有没有场景冲突，再确认安装。首次启用客户端增强时，需要匹配的本机 `BepInEx/interop` 文件。

地图、鱼种和装备可以由不同作者制作。装好额外的鱼包或渔具包后，管理员可以在 [OFCM 投放管理中心](https://github.com/OpenFisherCommunity/OFCM/blob/main/docs/PLACEMENTS.md)选择让鱼出现在哪片钓区、让新竿在哪家商店出售。普通服务端的[生态编辑器](https://github.com/OpenFisherCommunity/rf4_server_simulator/blob/main/docs/ecology-editor.md)则用来调整鱼群、深度带和热点。

## 交流与贡献

- **交流社区** · [加入 Discord][discord] · [GitHub Discussions](https://github.com/OpenFisherCommunity/rf4_server_simulator/discussions) · QQ 交流群 4 `1134665746` · QQ 交流群 5 `1135201674`
- **报告问题** · [环境、下载与存档](https://github.com/OpenFisherCommunity/RF4_HUB/issues) · [启动与连接](https://github.com/OpenFisherCommunity/OFCL/issues) · [玩法与后台](https://github.com/OpenFisherCommunity/rf4_server_simulator/issues) · [Mod 框架](https://github.com/OpenFisherCommunity/OFCM/issues)
- **参与开发** · 欢迎提交代码、测试、文档和翻译。请先读对应仓库的 `CONTRIBUTING.md`。反馈时请写明版本、启用的 Mod 和复现步骤，隐去账号、令牌与个人路径。

> 项目免费开源，供本地游玩、学习研究和可信局域网交流。我们不连接官方服务器，不提供游戏本体，也不销售整合包或安装服务，也不接受充值、捐款或赞助。Mod 仅供离线模拟环境使用，请自行核实来源。各项目的许可范围见仓库内的 `LICENSE`。

---

## English

**OpenFisherCommunity** brings together players, developers and mod authors building a local simulator for Russian Fishing 4. Bring your own **RF4 4.0.25034** client. On Windows, pick one starting point.

| I want to… | Start here |
| --- | --- |
| Keep separate saves for vanilla and modded play | Get the portable [RF4 Hub](https://github.com/OpenFisherCommunity/RF4_HUB/releases/latest) ZIP ending in `-win-x64.zip`. Import the game and create an environment for each setup. |
| Host a local game or play on a trusted LAN | Get the [server bundle](https://github.com/OpenFisherCommunity/rf4_server_simulator/releases/latest) ending in `-windows-amd64.zip`. Run `启动服务器.cmd` to host and `加入服务器.cmd` to play. [Quick start](https://github.com/OpenFisherCommunity/rf4_server_simulator/blob/main/README.en.md#quick-start) |
| Join a friend or diagnose a connection | [OFCL](https://github.com/OpenFisherCommunity/OFCL/blob/main/README.en.md) comes with the server bundle. Use the host’s address and a player account. Only the host needs to start a server. |
| Build or share a mod | Start with the [OFCM SDK](https://github.com/OpenFisherCommunity/OFCM/blob/main/docs/SDK.md), explore the [samples](https://github.com/OpenFisherCommunity/OFCM/tree/main/client/samples) and submit your work to the [community catalog](https://github.com/OpenFisherCommunity/OFCM/tree/main/community-mods). |

Custom waters require **OFCM 0.9.0** support on both the client and server. Hub checks dependencies and conflicts before installation. The enhanced client also needs matching local `BepInEx/interop` files. When combining packs, the host chooses which fishing areas receive extra species and which shops stock new tackle.

### Community

[Join Discord][discord] · [English documentation](https://openfishercommunity.github.io/rf4_server_simulator/en/) · [Discussions](https://github.com/OpenFisherCommunity/rf4_server_simulator/discussions) · QQ groups `1134665746` and `1135201674`

Report issues in the relevant repository with versions, enabled mods and steps to reproduce. Remove account details, tokens and personal paths from logs. Contributions to code, tests, guides and translations are welcome.

These free, open-source projects are for local play, research and trusted LANs. We do not connect to official servers, distribute the game, sell bundles or installation services, or accept payments, donations or sponsorships. Use mods only in offline simulator environments and check the source before installing. See each repository’s `LICENSE` for details.

[discord]: https://discord.gg/Yb5CJMVCY
