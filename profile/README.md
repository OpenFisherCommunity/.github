<div align="center">

# OpenFisherCommunity 渔猎社区

**俄罗斯钓鱼 4（RF4）单机模拟器与社区 Mod 生态**

*RF4 standalone simulator and modding ecosystem*

[简体中文](#关于我们) · [English](#english)

[![Stars](https://img.shields.io/github/stars/OpenFisherCommunity/rf4_server_simulator?style=flat-square&logo=github)](https://github.com/OpenFisherCommunity/rf4_server_simulator/stargazers)
[![Latest release](https://img.shields.io/github/v/release/OpenFisherCommunity/rf4_server_simulator?style=flat-square&label=latest)](https://github.com/OpenFisherCommunity/rf4_server_simulator/releases/latest)
[![License](https://img.shields.io/github/license/OpenFisherCommunity/rf4_server_simulator?style=flat-square)](https://github.com/OpenFisherCommunity/rf4_server_simulator/blob/main/LICENSE)

[下载最新版](https://github.com/OpenFisherCommunity/rf4_server_simulator/releases/latest) · [快速开始](https://github.com/OpenFisherCommunity/rf4_server_simulator#快速开始) · [交流社区](#交流社区) · [参与贡献](#参与贡献)

</div>

## 关于我们

OpenFisherCommunity 由玩家、开发者和 Mod 作者共同维护，目标是围绕俄罗斯钓鱼 4（RF4）建立一个开放、可复现、可测试的单机模拟器与 Mod 生态。

我们专注于本地游玩、学习研究和可信局域网交流，不提供游戏本体或未经授权的客户端资源，也不以私服运营或商业服务为目标。

> 当前客户端兼容基线：**4.0.25034**。项目免费开源、持续开发中；维护者不售卖服务端、整合包或安装服务，也不开放充值、捐款或赞助。

## 核心项目

| 项目 | 定位 | 适合谁 |
| --- | --- | --- |
| [rf4_server_simulator](https://github.com/OpenFisherCommunity/rf4_server_simulator) | 面向 RF4 的本地服务端模拟器，覆盖登录、地图、钓具、钓鱼结算、成长收藏、交易制作、后台管理等主链路。 | 想直接游玩、测试机制或参与服务端开发的玩家与贡献者。 |
| [OFCL](https://github.com/OpenFisherCommunity/OFCL) | 客户端入口与运行工具，包括本地控制中心、开源版登录器、联机连接和客户端诊断。 | 使用 Windows 完整包、连接可信局域网或排查客户端问题的玩家。 |
| [OFCM](https://github.com/OpenFisherCommunity/OFCM) | Mod 宿主与治理平台，支持托管代码、Native Hook、声明式内容和服务端 sidecar。 | 希望扩展内容、开发 Mod 或维护社区 Mod 名录的作者。 |
| [社区 Mod 名录](https://github.com/OpenFisherCommunity/OFCM/tree/main/community-mods) | 收录社区发布的 OFCM Mod 与仓库地址，方便发现和分发作品。 | 寻找 Mod、发布作品或参与兼容性验证的社区成员。 |

## 从这里开始

1. 前往 [Releases](https://github.com/OpenFisherCommunity/rf4_server_simulator/releases/latest) 下载 Windows 完整包。
2. 按 [快速开始](https://github.com/OpenFisherCommunity/rf4_server_simulator#快速开始) 解压、完成本机配置并启动服务器。
3. 遇到问题时先查阅 [文档中心](https://github.com/OpenFisherCommunity/rf4_server_simulator/tree/main/docs)，再到对应仓库提交 Issue。
4. 想尝试刚合入的功能，可以选择标记为 **Pre-release** 的 Preview 版本；更新前请备份存档与配置。

## 交流社区

| 渠道 | 入口 |
| --- | --- |
| Discord | [加入 OpenFisherCommunity](https://discord.gg/qaEQEG3TS) |
| QQ 交流群 4 | `1134665746` |
| QQ 交流群 5 | `1135201674` |
| Bug 与建议 | [rf4_server_simulator Issues](https://github.com/OpenFisherCommunity/rf4_server_simulator/issues) |
| 玩法与项目讨论 | [rf4_server_simulator Discussions](https://github.com/OpenFisherCommunity/rf4_server_simulator/discussions) |

反馈问题时，请附上发布版本、客户端版本、复现步骤，以及移除账号、token 和个人路径后的日志或截图。

## 参与贡献

- **玩家**：反馈实际游玩体验，帮助核对机制、复现问题并补充测试。
- **开发者**：提交代码、文档或回归测试。开始前请阅读对应仓库的贡献指南与项目约定。
- **Mod 作者**：基于 OFCM 开发作品，并通过社区 Mod 名录提交 PR 收录。
- **文档与翻译**：完善部署、玩法、调试说明，或参与多语言翻译与校对。

## 项目边界

- 本项目是服务端模拟器，不包含游戏本体，不连接官方服务器。
- 仅用于本地游玩、学习研究及可信局域网交流，请遵守适用法律法规、游戏服务条款和相关权利人的要求。
- 部分规则采用本地模拟，尚未完整复刻原版的概率、生态、经济与全部活动；有协议响应不代表对应玩法已经完整实现。
- 各仓库采用 MIT 许可证，具体范围以仓库内的 `LICENSE` 为准。

<div align="center">

如果这些项目对你有帮助，欢迎点 Star、分享给同样喜欢钓鱼与开源的朋友，或者直接参与下一次改进。

</div>

---

## English

OpenFisherCommunity is maintained by players, developers, and mod authors who want to build an open, reproducible, and testable standalone simulator and modding ecosystem for Russian Fishing 4 (RF4).

We focus on local play, learning and research, and trusted LAN environments. We do not provide the game client or unauthorized client assets, and the project is not intended to operate a private server or commercial service.

> Current client compatibility target: **4.0.25034**. The project is free, open source, and under active development. The maintainers do not sell servers, bundles, or installation services, and do not accept payments, donations, or sponsorships.

## Core projects

| Project | Purpose | Who it is for |
| --- | --- | --- |
| [rf4_server_simulator](https://github.com/OpenFisherCommunity/rf4_server_simulator) | A local RF4 server simulator covering login, maps, tackle, fishing settlement, progression and collections, trading and crafting, and administration. | Players who want to play, test mechanics, or contribute to the server. |
| [OFCL](https://github.com/OpenFisherCommunity/OFCL) | Client entry and runtime tools, including the local control center, open-source login tool, LAN connection, and client diagnostics. | Players using the Windows bundle, connecting over a trusted LAN, or troubleshooting the client. |
| [OFCM](https://github.com/OpenFisherCommunity/OFCM) | A mod host and governance layer supporting managed code, native hooks, declarative content, and server-side sidecars. | Mod authors who want to extend content or maintain the community mod catalog. |
| [Community mod catalog](https://github.com/OpenFisherCommunity/OFCM/tree/main/community-mods) | A catalog of community-published OFCM mods and repository links. | Players looking for mods and authors sharing their work. |

## Getting started

1. Download the Windows bundle from [Releases](https://github.com/OpenFisherCommunity/rf4_server_simulator/releases/latest).
2. Follow the [Quick start](https://github.com/OpenFisherCommunity/rf4_server_simulator/blob/main/README.en.md#quick-start) to extract the bundle, configure the client, and start the server.
3. Read the [documentation](https://github.com/OpenFisherCommunity/rf4_server_simulator/tree/main/docs) before filing an issue in the relevant repository.
4. To try recently merged features, choose a **Pre-release** Preview build. Back up saves and configuration before updating.

## Community

| Channel | Entry |
| --- | --- |
| Discord | [Join OpenFisherCommunity](https://discord.gg/qaEQEG3TS) |
| QQ group 4 | `1134665746` |
| QQ group 5 | `1135201674` |
| Bugs and suggestions | [rf4_server_simulator Issues](https://github.com/OpenFisherCommunity/rf4_server_simulator/issues) |
| Gameplay and project discussion | [rf4_server_simulator Discussions](https://github.com/OpenFisherCommunity/rf4_server_simulator/discussions) |

When reporting a problem, include the release version, client version, reproduction steps, and logs or screenshots with account IDs, tokens, and personal paths removed.

## Contributing

- **Players**: report gameplay experience and help verify mechanics, reproduce issues, and improve coverage.
- **Developers**: contribute code, documentation, or regression tests. Read the relevant repository's contribution guide and project conventions first.
- **Mod authors**: build with OFCM and submit entries to the community mod catalog.
- **Writers and translators**: improve deployment, gameplay, and debugging documentation, or help with translation and review.

## Project scope

- This is a server simulator. It does not include the game client and does not connect to official servers.
- It is intended only for local play, learning and research, and trusted LAN environments. Follow applicable laws, game service terms, and the requirements of the relevant rights holders.
- Some mechanics are locally simulated and do not fully reproduce the original probabilities, ecology, economy, or every event. A protocol response does not mean the corresponding gameplay is complete.
- Each repository uses the MIT License. See the repository's `LICENSE` for the exact scope.

<div align="center">

If these projects are useful to you, please consider starring or sharing them with other people who enjoy fishing and open source.

</div>
