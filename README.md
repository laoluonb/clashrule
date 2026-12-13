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
