# Clash Party（mihomo-party）自定义规则

这里保存本机 Clash Party 的**本地规则覆写**，不属于机场订阅，订阅更新不会覆盖。

## 对应关系

| 仓库文件 | 本机路径 |
| --- | --- |
| `rules/1a23e807276.yaml` | `~/Library/Application Support/mihomo-party/rules/1a23e807276.yaml` |

`1a23e807276` 是当前 Paoluz 订阅（profile）的 id。Clash Party 会把该文件的
`prepend` 规则合并到 `work/config.yaml` 的 `rules` 最前面，并保留其余订阅自带规则。

## 自定义规则（当前共 7 条）

| 规则 | 目标组 | 说明 |
| --- | --- | --- |
| `DOMAIN,push.onorca.dev,🦊 PAOLUZ` | 🦊 PAOLUZ | Orca 推送专用代理；必须排在最前，否则会被下面的 `onorca.dev` 直连规则匹配 |
| `DOMAIN-SUFFIX,orca.dev,🎯 绕过代理` | 🎯 绕过代理 | Orca 域名直连 |
| `DOMAIN-SUFFIX,onorca.dev,🎯 绕过代理` | 🎯 绕过代理 | Orca 域名直连 |
| `DOMAIN-SUFFIX,cloudcode-pa.googleapis.com,🧲 海外AI` | 🧲 海外AI | Antigravity / Gemini Code Assist 走支持地区节点 |
| `DOMAIN-SUFFIX,daily-cloudcode-pa.googleapis.com,🧲 海外AI` | 🧲 海外AI | 同上（`daily-` 前缀不是子域，需单独一条） |
| `DOMAIN-SUFFIX,cloudaicompanion.googleapis.com,🧲 海外AI` | 🧲 海外AI | 同上 |
| `DOMAIN-SUFFIX,aicode.googleapis.com,🧲 海外AI` | 🧲 海外AI | 同上 |

## 恢复方法

1. 把 `rules/1a23e807276.yaml` 复制回本机路径（覆盖前先备份）。
2. 同步进 `work/config.yaml` 的 `rules` 开头（或让 Clash Party 重新生成配置）。
3. 通过 mihomo 的 unix socket（`/tmp/mihomo-party-$(id -u)-<pid>.sock`）的
   `PUT /configs?force=true` 热重载，或重启 Clash Party。
