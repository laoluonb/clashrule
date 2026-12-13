# ClashRule

Clash / Mihomo 规则、分流配置和订阅转换模板。

## 目录结构

```text
configs/      Mihomo 配置
converters/   ACL4SSR 订阅转换模板
rules/        域名、IP 和应用规则
scripts/      辅助脚本
archive/      历史测试文件
```

## 推荐配置

[`configs/jhsub-clashrule.yaml`](./configs/jhsub-clashrule.yaml) 是公开脱敏版 Mihomo 配置：

- ChatGPT、Copilot 等 AI 服务使用 `🤖 AI 专用`
- GFW 匹配使用 `🛡️ GFW/异常代理`
- 已知国内域名和国内媒体使用 `🎯 全球直连`
- 未命中规则的流量使用 `🛡️ GFW/异常代理`
- 节点通过 `proxy-providers` 动态加载

使用前修改：

```yaml
proxy-providers:
  SUBSCRIPTION:
    url: "https://YOUR-SUBSCRIPTION-URL"
```

配置模板不含节点 UUID、Reality 参数、密码或私有订阅地址。

## 规则

规则文件位于 [`rules/`](./rules)：

- [`AI.list`](./rules/AI.list)：AI 服务
- [`Copilot.list`](./rules/Copilot.list)：Copilot
- [`Direct.list`](./rules/Direct.list)：直连
- [`ProxyLite.list`](./rules/ProxyLite.list)：补充代理
- [`Steam_CDN.list`](./rules/Steam_CDN.list)：Steam CDN
- `direct-domain-list.txt`、`googlecn.txt`：补充域名列表

## 订阅转换

[`converters/simple.ini`](./converters/simple.ini) 是 ACL4SSR 兼容的转换模板。仓库规则可通过 GitHub Raw 引用：

```text
https://raw.githubusercontent.com/laoluonb/clashrule/refs/heads/main/rules/AI.list
```

转换服务示例：

```text
https://api.asailor.org/sub
```

使用时请对原订阅地址进行 URL 编码，并把订阅令牌放在私有环境中。

## 安全说明

当前版本已移除旧的真实节点配置和 Base64 订阅文件。公开仓库不应提交：

- 节点 UUID、密码和订阅令牌
- Reality 公钥、短 ID 或私钥
- 带认证信息的订阅 URL
- 服务器管理密码和 SSH 凭据

旧提交历史中可能仍存在已移除的敏感文件；如这些凭据仍在使用，应先轮换凭据，再进行 Git 历史清理。

## Simple Mihomo 模板

[`configs/simple-mihomo.yaml`](configs/simple-mihomo.yaml) 是从 [`converters/simple.ini`](converters/simple.ini) 转换的独立配置，保留规则匹配顺序、地区组、自动选择、故障转移以及 ChatGPT、Copilot 和媒体分组。

在本地把 `proxy-providers.subscription.url` 的占位符替换成输出 `proxies:` 列表的 Mihomo 订阅地址，再在 Mihomo 客户端载入配置。使用 Sub-Store 时，填输出节点列表的链接；需要认证的订阅只在本地配置。以后向该订阅添加节点，刷新节点提供器即可更新各策略组。

地区组按节点名称里的旗帜、地区名或常见代码筛选。INI 的逐条重命名和自动加旗帜仍由订阅转换器处理。

Sub-Store 的「mihomo 配置」文件可在「脚本操作 → 链接」中使用 [`configs/simple-substore.yaml`](configs/simple-substore.yaml) 的 Raw 地址；节点由该文件所选的订阅提供。
