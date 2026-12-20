<div align="center">

# OpenFisherCommunity 渔猎社区

**俄罗斯钓鱼 4（RF4）本地模拟器、联机工具与社区 Mod**

[简体中文](#从哪里开始) · [English](#english)

[玩家下载](https://github.com/OpenFisherCommunity/rf4_server_simulator/releases/latest) · [RF4 Hub 桌面版](https://github.com/OpenFisherCommunity/RF4_HUB/releases/latest) · [社区 Mod 名录](https://github.com/OpenFisherCommunity/OFCM/tree/main/community-mods) · [在线文档](https://openfishercommunity.github.io/rf4_server_simulator/)

</div>

## 从哪里开始

我们是一起做 RF4 本地模拟器的玩家、开发者和 Mod 作者。你可以在自己的电脑上配竿、找鱼、收集奖杯，也可以和朋友在可信局域网里联机，或为离线环境制作一片新水域。

请准备 Windows 10/11 x64 和自己的 **RF4 4.0.25034** 游戏目录。在 [RF4SS 正式版发布页](https://github.com/OpenFisherCommunity/rf4_server_simulator/releases/latest) 展开 **Assets**，按下表选一个 ZIP。若当前正式版只有旧格式的服务端包，可以下载 [RF4 Hub 桌面版](https://github.com/OpenFisherCommunity/RF4_HUB/releases/latest)，由 Hub 准备匹配的服务端。

| 我想做什么 | 选择与下一步 |
| --- | --- |
| 单机、开纯净服、加入朋友 | 选 `RF4SS-Hub-<版本>-win-x64.zip`。完整解压，打开 `RF4-Hub/RF4Hub.exe`。自己玩就选择游戏目录，加入朋友就粘贴房主发来的邀请。 |
| 在本机玩社区 Mod | 选 `RF4SS-Hub-Mod-<版本>-win-x64.zip`。从同一个 Hub 入口建档，在「MOD 中心」选择可信的 Mod。包内已备好客户端运行库、预编译服务端和 interop。 |
| 手动部署服务进程 | 选 `RF4SS-Core-*`，自行配置服务、证书和 Hosts。[部署说明](https://github.com/OpenFisherCommunity/rf4_server_simulator/blob/main/docs/deploy.md) |
| 做一张地图或一个 Mod | 从 OFCM 的代码发布页下载 SDK，根据教程创建内容包，按需提交到社区名录。[OFCM 发布](https://github.com/OpenFisherCommunity/OFCM/releases) · [SDK 快速开始](https://github.com/OpenFisherCommunity/OFCM/blob/main/docs/SDK.md) |

想体验新功能，可到[全部发布](https://github.com/OpenFisherCommunity/rf4_server_simulator/releases)选择标有 **Pre-release** 的版本。请先备份旧存档。OFCL 的登录和服务控制已迁入 Hub，保留旧服的玩家可按[迁移指南](https://github.com/OpenFisherCommunity/RF4_HUB/blob/main/docs/migration-from-ofcl.md)转移进度。

## 给社区地图搭配鱼种和装备

以社区名录中的「威海 · 青屿湾」为例，独立水域需要客户端和服务端都支持 **OFCM 0.9.0**。在 Hub 里选择地图并点「检查并预览」，先看缺少哪些前置、有没有场景冲突，再确认安装。Hub 会随 Mod 整合包准备匹配的 BepInEx 运行环境和固定 interop 资源，玩家无需自行寻找程序集。

地图、鱼种和装备可以由不同作者制作。装好额外的鱼包或渔具包后，管理员可以在 [OFCM 投放管理中心](https://github.com/OpenFisherCommunity/OFCM/blob/main/docs/PLACEMENTS.md)选择让鱼出现在哪片钓区、让新竿在哪家商店出售。普通服务端的[生态编辑器](https://github.com/OpenFisherCommunity/rf4_server_simulator/blob/main/docs/ecology-editor.md)则用来调整鱼群、深度带和热点。

## 交流与贡献

- **交流社区** · [加入 Discord][discord] · [GitHub Discussions](https://github.com/OpenFisherCommunity/rf4_server_simulator/discussions) · QQ 交流群 4 `1134665746` · QQ 交流群 5 `1135201674`
- **报告问题** · [Hub、登录与连接](https://github.com/OpenFisherCommunity/RF4_HUB/issues) · [玩法与后台](https://github.com/OpenFisherCommunity/rf4_server_simulator/issues) · [Mod 框架](https://github.com/OpenFisherCommunity/OFCM/issues)
- **参与开发** · 欢迎提交代码、测试、文档和翻译。请先读对应仓库的 `CONTRIBUTING.md`。反馈时请写明版本、启用的 Mod 和复现步骤，隐去账号、令牌与个人路径。

> 项目免费开源，供本地游玩、学习研究和可信局域网交流。我们不连接官方服务器，不提供游戏本体，也不销售整合包或安装服务，也不接受充值、捐款或赞助。Mod 仅供离线模拟环境使用，请自行核实来源。各项目的许可范围见仓库内的 `LICENSE`。

---

## English

**OpenFisherCommunity** brings together players, developers and mod authors building a local simulator for Russian Fishing 4. Bring your own **RF4 4.0.25034** game directory on Windows 10/11 x64. Open **Assets** on the [RF4SS stable release](https://github.com/OpenFisherCommunity/rf4_server_simulator/releases/latest) and choose one ZIP. If the stable release still has the older server package, download the [RF4 Hub desktop app](https://github.com/OpenFisherCommunity/RF4_HUB/releases/latest) and let it prepare a compatible server.

| I want to… | Choose this download |
| --- | --- |
| Play solo, host vanilla or join a friend on a trusted LAN | Get `RF4SS-Hub-<version>-win-x64.zip`. Extract it and run `RF4-Hub/RF4Hub.exe`. Choose your game folder for solo play or paste the host’s invitation to join. |
| Play community mods locally | Get `RF4SS-Hub-Mod-<version>-win-x64.zip` and create an environment in Hub. The bundle includes the client runtime, prebuilt server and matching interop files. |
| Run the services manually | Get `RF4SS-Core-*` and configure your services, certificates and Hosts entries. [Deployment guide](https://github.com/OpenFisherCommunity/rf4_server_simulator/blob/main/docs/deploy.md) |
| Build or share a mod | Use the [OFCM SDK guide](https://github.com/OpenFisherCommunity/OFCM/blob/main/docs/SDK.md) and [community catalog](https://github.com/OpenFisherCommunity/OFCM/tree/main/community-mods). |

Back up your saves before trying a build marked **Pre-release**. RF4 Hub maintains the sign-in tools formerly distributed as OFCL. Existing players can follow the [migration guide](https://github.com/OpenFisherCommunity/RF4_HUB/blob/main/docs/migration-from-ofcl.md).

Custom waters require **OFCM 0.9.0** support on both the client and server. Hub checks dependencies and conflicts before installation and includes the matching BepInEx runtime and fixed interop resources in the Mod distribution. When combining packs, the host chooses which fishing areas receive extra species and which shops stock new tackle.

### Community

[Join Discord][discord] · [English documentation](https://openfishercommunity.github.io/rf4_server_simulator/en/) · [Discussions](https://github.com/OpenFisherCommunity/rf4_server_simulator/discussions) · QQ groups `1134665746` and `1135201674`

Report issues in the relevant repository with versions, enabled mods and steps to reproduce. Remove account details, tokens and personal paths from logs. Contributions to code, tests, guides and translations are welcome.

These free, open-source projects are for local play, research and trusted LANs. We do not connect to official servers, distribute the game, sell bundles or installation services, or accept payments, donations or sponsorships. Use mods only in offline simulator environments and check the source before installing. See each repository’s `LICENSE` for details.

[discord]: https://discord.gg/Yb5CJMVCY
