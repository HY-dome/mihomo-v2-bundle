# Mihomo 免费节点规则分流配置包

## 文件
- `config.yaml`：Mihomo / Clash Meta 配置。
- `README.md`：使用说明。

## 功能
- 规则模式：中国大陆常见域名及中国大陆 IP 直连，其余流量默认走自动选择。
- YouTube、Netflix、Telegram 分别设有独立策略组。
- 汇总 13 个公开来源：Barabama/FreeNodes 的 10 个 YAML 文件，加上 3 个补充订阅源（见「节点来源」）；提供器每小时更新。
- 提供器健康检查每 5 分钟；自动选择组每 5 分钟测速，且开启 `lazy: true`——只在真正选用该组时才测速，避免启动阶段对两万多个节点做全量测速。
- 全部 13 个 provider 均配置 `exclude-filter`，剔除「剩余流量」「到期时间」「官网」「客服」一类伪节点。
- 默认仅监听本机，`allow-lan: false`。

## 订阅地址

主用（raw，改动后最快生效，匿名可访问）：

```
https://raw.githubusercontent.com/HY-dome/mihomo-v2-bundle/main/config.yaml
```

备用（内容相同，raw 不可达时替换使用）：

```
https://cdn.jsdelivr.net/gh/HY-dome/mihomo-v2-bundle@main/config.yaml
https://github.com/HY-dome/mihomo-v2-bundle/raw/main/config.yaml
```

三个地址返回的都是 `config.yaml` 原文（不是网页 HTML），客户端「订阅 / Profiles」里任选其一粘贴即可。仓库为公开仓库，无需 Token。注意 jsDelivr 有 CDN 缓存，更新配置后拉到的可能仍是旧版本，验证改动是否生效请用第一个 raw 地址。

## 导入步骤
1. 安装支持 Mihomo 内核的客户端，常用客户端见下方「常用客户端」。
2. 导入 `config.yaml`。
3. 首次启动等待提供器下载节点。
4. 选择 `🚀 自动选择`，或分别调整 YouTube、Netflix、Telegram 策略组。

## 常用客户端

| 客户端 | 平台 | 链接 |
| --- | --- | --- |
| Clash Verge Rev | Windows / macOS / Linux | [github.com/clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) |
| Mihomo Party | Windows / macOS / Linux | [github.com/mihomo-party-org/mihomo-party](https://github.com/mihomo-party-org/mihomo-party) |
| FlClash | Windows / macOS / Linux / Android | [github.com/chen08209/FlClash](https://github.com/chen08209/FlClash) |
| Clash Nyanpasu | Windows / macOS / Linux | [github.com/libnyanpasu/clash-nyanpasu](https://github.com/libnyanpasu/clash-nyanpasu) |
| ClashX Meta | macOS | [github.com/MetaCubeX/ClashX.Meta](https://github.com/MetaCubeX/ClashX.Meta) |
| Karing | Windows / macOS / Android / iOS | [github.com/KaringX/karing](https://github.com/KaringX/karing) |
| OpenClash | OpenWrt 路由器 | [github.com/vernesong/OpenClash](https://github.com/vernesong/OpenClash) |
| Stash | macOS / iOS（闭源付费） | [stash.ws](https://stash.ws) |

以上前 7 个均基于 Mihomo（Clash.Meta）内核、开源免费；Stash 为闭源付费客户端，可导入 Clash 系配置但不使用 Mihomo 内核。

## 节点来源

Barabama/FreeNodes 提供的 10 个 YAML 文件：

- [Barabama/FreeNodes](https://github.com/Barabama/FreeNodes)：`cfmem` · `clashmeta` · `clashnode` · `clashstair` · `datiya` · `freeclashnode` · `fxrj` · `nodev2ray` · `oneclash` · `yudou`

补充订阅源（完整 Clash 配置，作为 proxy-provider 引入，仅取其 `proxies`）：

| provider | 上游地址 | 作者 / 项目 |
| --- | --- | --- |
| `freenodes-735` | [735754647.github.io/Free-Nodes/clash.yaml](https://735754647.github.io/Free-Nodes/clash.yaml) | [735754647/Free-Nodes](https://github.com/735754647/Free-Nodes) |
| `cmfa-merged` | [Komeiji6/Clash-config/cmfa-merged-config.yaml](https://raw.githubusercontent.com/Komeiji6/Clash-config/main/cmfa-merged-config.yaml) | [Komeiji6/Clash-config](https://github.com/Komeiji6/Clash-config) |
| `cr-hopper` | [Agumuzi/crhopper/CR-Hopper.yaml](https://raw.githubusercontent.com/Agumuzi/crhopper/main/CR-Hopper.yaml) | [Agumuzi/crhopper](https://github.com/Agumuzi/crhopper) |

公开源会变化，某些 URL 可能失效、返回空列表或格式不兼容。若某个提供器报错，可从 `proxy-providers` 删除该项，并从自动选择组的 `use` 列表同步删除同名项。上表三个源是完整配置文件（含自己的策略组与规则），本配置只取其中的 `proxies`，不继承其规则。

## 安全提醒
免费节点由第三方运营，无法保证身份、日志政策、稳定性或安全性。不要使用免费节点登录网银、交易所、支付账户，也不要处理钱包私钥或助记词。默认关闭局域网共享以降低暴露风险。

## 兼容与验证
本配置面向 Mihomo 内核，不保证兼容旧版 Clash。已用 Mihomo Meta v1.19.35 执行 `mihomo -t` 配置测试并通过；把 13 个 provider 预先下载为本地文件后实际启动内核，13 个提供器全部加载成功（未过滤约 21798 个节点，加 `exclude-filter` 后 21783 个，剔除 15 个伪节点；无重名报错）。未做真实连通性、测速、流媒体解锁或安全测试，域名规则不能保证 Netflix 地区内容解锁。

## 🙏 上游来源与特别致谢（Credits & Acknowledgements）

本项目在免费节点数据整合方面使用了以下公开上游来源，仓库名均为超链接，可直接跳转：

| 上游仓库 | 作者 | 本项目引用的数据文件 |
| --- | --- | --- |
| [Barabama/FreeNodes](https://github.com/Barabama/FreeNodes) | Barabama | [cfmem.yaml](https://raw.githubusercontent.com/Barabama/FreeNodes/main/nodes/cfmem.yaml) 等 10 个 YAML |
| [735754647/Free-Nodes](https://github.com/735754647/Free-Nodes) | 735754647 | [clash.yaml](https://735754647.github.io/Free-Nodes/clash.yaml) |
| [Komeiji6/Clash-config](https://github.com/Komeiji6/Clash-config) | Komeiji6 | [cmfa-merged-config.yaml](https://raw.githubusercontent.com/Komeiji6/Clash-config/main/cmfa-merged-config.yaml) |
| [Agumuzi/crhopper](https://github.com/Agumuzi/crhopper) | Agumuzi | [CR-Hopper.yaml](https://raw.githubusercontent.com/Agumuzi/crhopper/main/CR-Hopper.yaml) |

感谢项目作者、维护者及所有节点数据贡献者，在公开节点收集、整理、更新和分享方面所作出的工作。如果这些源对你有帮助，建议到上面四个仓库点个 ⭐ Star，这是对维护者最直接的支持。

本项目引用的上游数据文件包括（均可点击查看原文）：

[cfmem](https://raw.githubusercontent.com/Barabama/FreeNodes/main/nodes/cfmem.yaml) · [clashmeta](https://raw.githubusercontent.com/Barabama/FreeNodes/main/nodes/clashmeta.yaml) · [clashnode](https://raw.githubusercontent.com/Barabama/FreeNodes/main/nodes/clashnode.yaml) · [clashstair](https://raw.githubusercontent.com/Barabama/FreeNodes/main/nodes/clashstair.yaml) · [datiya](https://raw.githubusercontent.com/Barabama/FreeNodes/main/nodes/datiya.yaml) · [freeclashnode](https://raw.githubusercontent.com/Barabama/FreeNodes/main/nodes/freeclashnode.yaml) · [fxrj](https://raw.githubusercontent.com/Barabama/FreeNodes/main/nodes/fxrj.yaml) · [nodev2ray](https://raw.githubusercontent.com/Barabama/FreeNodes/main/nodes/nodev2ray.yaml) · [oneclash](https://raw.githubusercontent.com/Barabama/FreeNodes/main/nodes/oneclash.yaml) · [yudou](https://raw.githubusercontent.com/Barabama/FreeNodes/main/nodes/yudou.yaml) · [freenodes-735](https://735754647.github.io/Free-Nodes/clash.yaml)（clash.yaml） · [cmfa-merged](https://raw.githubusercontent.com/Komeiji6/Clash-config/main/cmfa-merged-config.yaml)（cmfa-merged-config.yaml） · [cr-hopper](https://raw.githubusercontent.com/Agumuzi/crhopper/main/CR-Hopper.yaml)（CR-Hopper.yaml）

其中三个补充订阅源需单独说明：它们本身是完整的 Clash/Mihomo 配置（带自己的策略组、规则与 DNS 设定），本项目仅以 proxy-provider 形式取用其中的 `proxies` 列表，不复制、不改写其规则，也不声称对其节点质量或可用性负责。感谢 [735754647](https://github.com/735754647)、[Komeiji6](https://github.com/Komeiji6)、[Agumuzi](https://github.com/Agumuzi) 持续整理并公开这些节点数据。

感谢所有开源贡献者的无私分享！

### 分发与加速服务

上文「订阅地址」中的主用与备用链接依赖以下公开服务提供托管与分发，一并致谢：

- [GitHub](https://github.com) 及其 Raw 服务：公开仓库托管与 `raw.githubusercontent.com` 直链
- [jsDelivr](https://www.jsdelivr.com)：免费开源 CDN 加速，提供备用订阅地址

这些服务与上游节点数据无关，仅承担文件分发；其可用性、限速与政策以各自官方说明为准。

本项目仅对公开来源进行配置整合与规则分流，不宣称拥有上游节点、服务器或相关服务。上游数据的版权、许可及使用条件以各原始项目说明为准。

如上游作者认为引用信息需要调整，请通过项目 Issues 联系维护者，我们将及时处理。

> Respect the upstream. Give credit to the creators. Keep open source collaborative.
