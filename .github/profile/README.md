<div align="center">

# 🎣 OpenFisherCommunity

**俄罗斯钓鱼 4（RF4）单机模拟与社区 Mod 生态**

*A community-built standalone simulator and modding platform for Russian Fishing 4*

[服务器模拟器](https://github.com/OpenFisherCommunity/rf4_server_simulator) · [Mod 框架](https://github.com/OpenFisherCommunity/OFCM) · [社区 Mod 名录](https://github.com/OpenFisherCommunity/OFCM/tree/main/community-mods) · [文档](https://github.com/OpenFisherCommunity/OFCM/tree/main/docs)

</div>

## 🚀 项目

### [rf4_server_simulator](https://github.com/OpenFisherCommunity/rf4_server_simulator) — RF4 私服模拟器

面向客户端 `4.0.25034` 的本地服务器模拟器：复刻登录 / realtime / 游戏内网协议，
内置世界时钟、逐日天气、鱼口与经济系统、管理后台与玩家级数据存储。

- 纯 Go 实现，SQLite 存储，单机即可运行
- 管理面板支持钓鱼限制调参、物品/邮件/成就运营与 tunables 热更新
- 面向 **单机模拟与离线研究环境**，不连接官方服务器

### [OFCM](https://github.com/OpenFisherCommunity/OFCM) — OpenFisherCommunityMods

RF4 的 Mod 宿主、治理层与双端内容扩展平台。不把混淆内部结构伪装成稳定 API，
而是提供可重复的接入与治理手段：

- 四种运行方式：`managed`（C#）· `native`（Hook）· `declarative`（纯数据）· `sidecar`（服务端进程）
- 内容协商 / 玩家级内容隔离 / Ed25519 包签名 / 失败隔离 / RPC + SSE
- 服务端以 **Overlay** 形式叠加到 `rf4_server_simulator`，不复制上游本体
- 内置 Web Manager：ZIP 安装、启停、隔离卸载、Trust Store、Hook 状态

> ⚠️ OFCM 与模拟器都只面向单机模拟器或离线环境。不连接官方服务器，
> 不修改或分发 `GameAssembly.dll`，也不承诺 Mod 代码是安全沙箱。

## 📦 社区 Mod

社区 Mod 名录收录社区发布的 OFCM Mod：[community-mods/](https://github.com/OpenFisherCommunity/OFCM/tree/main/community-mods)

🎣 **欢迎 Mod 作者提交 PR 收录你的作品**——收录要求与条目格式见名录 README。
名录只做展示与索引，不代表维护者对安全性的背书。

## 🤝 参与贡献

- Bug / 功能建议：在对应仓库提 [Issue](https://github.com/OpenFisherCommunity/OFCM/issues)
- 代码与文档：Fork → 分支 → PR；服务器改动请基于锁定提交并通过 `verify.ps1` 全量测试
- Mod 作者：按 [收录指引](https://github.com/OpenFisherCommunity/OFCM/tree/main/community-mods) 提交名录 PR

## 📄 许可证

各仓库见其 `LICENSE`（[OFCM · MIT](https://github.com/OpenFisherCommunity/OFCM/blob/main/LICENSE)）。
