# Shadowrocket Config

Shadowrocket 订阅配置：

```text
https://raw.githubusercontent.com/xinworks/shadowrocket-split/main/shadowrocket.conf
```

## 规则集维护

订阅从本仓库加载六份规则集。港股金融清单由本仓库维护，收录券商、银行、行情服务的域名和富途 IP 段，默认走香港。[港股金融规则集](rules/HKFinance.list)

Microsoft、Apple、ChinaMedia 和 ASN-CN 四份清单均指向国内服务。App Store 域名由 Apple 列表覆盖。ASN-CN 包含 36 个核心运营商和互联网企业的 ASN，其余 IP 继续匹配 `GEOIP,CN` 和 `FINAL`。[查看规则集](rules/)

四份国内清单最初于 2026-11-29 从 `https://yfamilys.com/rule/` 下的同名文件导入。更新时请检查上游文件的差异，再提交到 `main` 下的 `rules/` 目录。客户端下次刷新规则集时会读取已提交的版本。

GitHub 核心域名（含订阅下载域名 `raw.githubusercontent.com`）、`copilot.microsoft.com`、`onedrive.live.com`、`tenor.com` 和 `crashlytics.com` 优先走国际服务。GitHub 规则集精确匹配 22 个 Actions 存储和 Copilot 主机，优先于微软列表中的 `windows.net` 和 `azure.com` 后缀规则，走国际服务。[GitHub 规则集](rules/GitHub.list)

## 业务策略组

| 策略组 | 默认出口 | 适用流量 |
| --- | --- | --- |
| 🪙 加密策略 | 日本 | Binance、Bybit |
| 📈 港股金融 | 香港 | OCBC、IBKR、TradingView、老虎证券、富途 / moomoo、长桥 / LongPort，以及富途行情和交易相关 IP 段 |
| 🏠 国内服务 | DIRECT | Linear、Wise / TransferWise、ZA Bank、Mox 等指定服务，以及国内规则集和中国大陆 IP |
| 🌍 国际服务 | 美国 | GitHub、Copilot 等前置例外和所有未命中流量 |

四组均可手动选择日本、香港、新加坡、美国或直连。切换国际服务出口时，兜底流量随之切换。

## 匹配顺序

本地和私网地址按通用设置绕过代理。进入规则匹配的流量依次检查以下条件，首条命中生效。

1. Tailscale 公网服务走 `DIRECT`，设备域名和 tailnet 网段走内置隧道。
2. 加密服务走「加密策略」，券商、行情、OCBC 和 IBKR 的专用规则走「港股金融」。
3. GitHub 及其他指定国际入口走「国际服务」。例如 `onedrive.live.com` 优先于微软列表中的 `live.com`。
4. 明确指定的直连服务、四份国内规则集和 `GEOIP,CN` 走「国内服务」。
5. `FINAL,🌍 国际服务` 接管其余流量。

## 出口节点筛选

```text
🇺🇸 美国节点
  类型: fallback
  筛选: 美国 / US / States / American 等关键词
  倍率: 保留大于 1.5x 且低于 5x 的已标注节点
  探测: 每 300 秒检测，3 秒超时

🇯🇵 日本节点
  类型: fallback
  筛选: 日本 / JP / Japan 等关键词
  倍率: 保留大于 1.5x 且低于 5x 的已标注节点
  探测: 每 300 秒检测，3 秒超时

🇸🇬 新加坡节点
  类型: fallback
  筛选: 新加坡 / 狮城 / SG / Singapore 等关键词
  倍率: 保留大于 1.5x 且低于 5x 的已标注节点
  探测: 每 300 秒检测，3 秒超时

🇭🇰 香港节点
  类型: url-test
  筛选: 香港 / HK / Hong Kong 等关键词
  倍率: 保留大于 1.5x 且低于 5x 的已标注节点
  探测: 每 300 秒检测，3 秒超时，优先选择低延迟节点
```

## Tailscale

在 Shadowrocket 的「设置 → Tailscale」中启用内置隧道，并完成 tailnet 认证。访问设备时，可以使用完整的 MagicDNS 名称（如 `nas.example.ts.net`）或设备 IP。

| 目标 | 策略 |
| --- | --- |
| `tailscale.com` 及其子域名（登录、控制服务、DERP 中继） | `DIRECT` |
| `ts.net` 及其子域名 | `TAILSCALE`，设备名由内置 MagicDNS 解析 |
| `100.64.0.0/10` 和 `fd7a:115c:a1e0::/48` | `TAILSCALE` |


## 维护原则

- 港股金融规则统一写入 `rules/HKFinance.list`。主配置将专用规则排在可能覆盖它们的通用规则之前。新增域名优先使用 `DOMAIN-SUFFIX`，减少关键词误匹配。
- 富途 / moomoo 保留社区 CIDR 和本地日志补充的地址，以覆盖直接连接 IP 的流量。共享网段可能同时匹配其他服务。
- 地区节点池保留未标注倍率的节点。已标注倍率的节点须大于 1.5x 且低于 5x。
