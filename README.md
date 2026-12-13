# ClashRule

Clash / Mihomo 规则、分流配置和订阅转换模板。

## 文件说明

| 文件 | 用途 |
| --- | --- |
| [`jhsub-clashrule.yaml`](./jhsub-clashrule.yaml) | 脱敏版 Mihomo 配置，包含 AI、GFW、国内直连和流媒体分组 |
| [`simple.ini`](./simple.ini) | ACL4SSR 订阅转换模板 |
| [`cf1.yaml`](./cf1.yaml) | 示例 Mihomo 配置 |
| [`AI.list`](./AI.list) | AI 服务规则 |
| [`Copilot.list`](./Copilot.list) | Copilot 规则 |
| [`Direct.list`](./Direct.list) | 直连规则 |
| [`ProxyLite.list`](./ProxyLite.list) | 代理规则 |
| [`Steam_CDN.list`](./Steam_CDN.list) | Steam CDN 直连规则 |

## `jhsub-clashrule.yaml`

这是一个不含节点凭据的公开模板。使用前只需修改：

```yaml
proxy-providers:
  SUBSCRIPTION:
    url: "https://YOUR-SUBSCRIPTION-URL"
```

请替换为自己的订阅地址。不要把包含订阅令牌、UUID、密码、Reality 公钥或私钥的真实配置提交到公开仓库。

默认分流逻辑：

- ChatGPT、Copilot 等 AI 服务进入 `🤖 AI 专用`
- GFW 规则进入 `🛡️ GFW/异常代理`
- 已知国内域名和国内媒体进入 `🎯 全球直连`
- 未命中规则的流量进入 `🛡️ GFW/异常代理`
- 节点延迟测试使用 Google 204 地址

如果希望未命中规则的流量默认直连，把最后一条规则改成：

```yaml
- MATCH,🎯 全球直连
```

## 订阅转换

仓库中的 `simple.ini` 可用于 ACL4SSR 兼容的订阅转换服务。仓库规则地址使用 GitHub Raw，例如：

```text
https://raw.githubusercontent.com/laoluonb/clashrule/main/AI.list
```

转换服务示例：

```text
https://api.asailor.org/sub
```

实际使用时，请对原订阅地址进行 URL 编码，并把订阅令牌放在私有环境中。

## 安全说明

本仓库只放规则和脱敏配置。节点名称、服务器地址、UUID、密码、Reality 参数和私有订阅地址都属于敏感信息，不应提交到公开 GitHub 仓库。
