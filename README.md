# Mihomo 免费节点规则分流配置包

## 文件
- `config.yaml`：Mihomo / Clash Meta 配置。
- `README.md`：使用说明。

## 功能
- 规则模式：中国大陆常见域名及中国大陆 IP 直连，其余流量默认走自动选择。
- YouTube、Netflix、Telegram 分别设有独立策略组。
- 汇总 10 个 Barabama/FreeNodes 公开 YAML 来源；提供器每小时更新。
- 提供器健康检查每 5 分钟；自动选择组每 5 分钟测速。
- 默认仅监听本机，`allow-lan: false`。

## 导入步骤
1. 安装支持 Mihomo 内核的客户端。
2. 导入 `config.yaml`。
3. 首次启动等待提供器下载节点。
4. 选择 `🚀 自动选择`，或分别调整 YouTube、Netflix、Telegram 策略组。

## 节点来源
https://github.com/Barabama/FreeNodes

公开源会变化，某些 URL 可能失效、返回空列表或格式不兼容。若某个提供器报错，可从 `proxy-providers` 删除该项，并从自动选择组的 `use` 列表同步删除同名项。

## 安全提醒
免费节点由第三方运营，无法保证身份、日志政策、稳定性或安全性。不要使用免费节点登录网银、交易所、支付账户，也不要处理钱包私钥或助记词。默认关闭局域网共享以降低暴露风险。

## 兼容与验证
本配置面向 Mihomo 内核，不保证兼容旧版 Clash。已检查 YAML 可解析且所有 provider 均被自动选择组引用；未在此环境启动 Mihomo 核心，也未进行真实连通性、流媒体解锁或安全测试。域名规则不能保证 Netflix 地区内容解锁。
