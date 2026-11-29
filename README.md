# Shadowrocket Config

Shadowrocket 订阅配置：

```text
https://raw.githubusercontent.com/xinworks/ssconfig/main/sr.conf
```

## 规则集维护

订阅从本仓库的 [rules 目录](rules/) 加载全部七个规则集。国内服务使用 Microsoft、Apple、AppStore、ChinaMedia 和 ASN-CN，国际服务使用 ProxyMedia 和 Proxy。

这些文件于 2026-11-29 从 `https://yfamilys.com/rule/` 下的同名文件导入。更新时请检查上游文件的差异，再提交到 `main` 下的 `rules/` 目录。客户端下次刷新规则集时会读取已提交的版本。

GitHub（含订阅下载域名 `raw.githubusercontent.com`）、`copilot.microsoft.com`、`onedrive.live.com`、`tenor.com` 和 `crashlytics.com` 的国际分流规则写在 `sr.conf` 中，优先于国内规则集。

## 策略总览

```text
流量进入
  |
  +-- 私网/本地地址
  |      -> 绕过代理
  |
  +-- Tailscale 公网服务（tailscale.com）
  |      -> DIRECT
  |
  +-- tailnet 设备域名和 IP 地址
  |      -> TAILSCALE
  |
  +-- GitHub、Copilot 网页、OneDrive 网页、Tenor 和 Crashlytics
  |      -> 🌍 国际服务
  |
  +-- 加密相关域名
  |      -> 🪙 加密策略
  |           默认: 🇯🇵 日本出口
  |           可选: 美国 / 新加坡 / 香港 / DIRECT
  |
  +-- 新加坡金融相关域名
  |      -> 🏦 金融策略
  |           默认: 🇸🇬 新加坡节点
  |           当前包括: OCBC / IBKR
  |
  +-- 港股券商相关域名与富途关键 IP 段
  |      -> 📈 港股策略
  |           默认: 🇭🇰 香港节点
  |           当前包括: 老虎证券 / 富途 / 长桥
  |
  +-- 国内服务规则
  |      -> 🏠 国内服务
  |           默认: DIRECT
  |           可选: 香港 / 新加坡 / 美国 / 日本
  |
  +-- 国际服务规则集
  |      -> 🌍 国际服务
  |           默认: 🇺🇸 美国节点
  |           可选: 日本 / 香港 / 新加坡 / DIRECT
  |
  +-- 其它所有未命中
         -> 🌐 默认出口
              默认: 🇺🇸 美国节点
              可选: 日本 / 香港 / 新加坡 / DIRECT
```

## 匹配顺序

规则按顺序匹配，先命中先使用：

```text
1. tailscale.com 公网服务 -> DIRECT；ts.net 设备域名和 tailnet 网段 -> TAILSCALE
2. GitHub 与大陆访问受限的服务入口 -> 🌍 国际服务
3. 加密相关服务 -> 🪙 加密策略
4. OCBC / IBKR -> 🏦 金融策略
5. TradingView / 老虎证券 / 富途 / 长桥 -> 📈 港股策略
6. 国内服务 / CN / Apple / Microsoft -> 🏠 国内服务
7. 国际代理规则 -> 🌍 国际服务
8. 其它所有 -> 🌐 默认出口
```

## 策略组

```text
🪙 加密策略
  默认: 🇯🇵 日本出口
  用途: Binance、Bybit 等加密相关服务，默认走日本出口

🏦 金融策略
  默认: 🇸🇬 新加坡节点
  用途: OCBC、IBKR 等新加坡金融相关服务
  可选: 香港 / 美国 / 日本 / DIRECT

📈 港股策略
  默认: 🇭🇰 香港节点
  用途: TradingView、老虎证券、富途、长桥等港股相关服务
  可选: 新加坡 / 美国 / 日本 / DIRECT

🏠 国内服务
  默认: DIRECT
  用途: 国内服务、Apple/Microsoft 国内可直连部分、中国媒体、CN ASN、GEOIP CN

🌍 国际服务
  默认: 🇺🇸 美国节点
  用途: 代理媒体和通用国际代理规则

🌐 默认出口
  默认: 🇺🇸 美国节点
  用途: 所有未命中的兜底流量
```

## 出口节点筛选

```text
🇺🇸 美国节点
  类型: fallback
  筛选: 美国 / US / States / American 等关键词
  倍率: 保留大于 1.5x 且低于 5x 的已标注节点
  探测: 每 300 秒检测，3 秒超时

🇯🇵 日本出口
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

## 当前定向规则

在 Shadowrocket 的「设置 → Tailscale」中启用内置隧道，并完成 tailnet 认证。访问设备时，可以使用完整的 MagicDNS 名称（如 `nas.example.ts.net`）或设备 IP。

| 目标 | 策略 |
| --- | --- |
| `tailscale.com` 及其子域名（登录、控制服务、DERP 中继） | `DIRECT` |
| `ts.net` 及其子域名 | `TAILSCALE`，设备名由内置 MagicDNS 解析 |
| `100.64.0.0/10` 和 `fd7a:115c:a1e0::/48` | `TAILSCALE` |

```text
加密策略:
  Binance 相关域名
  Bybit 相关域名

金融策略:
  OCBC
  IBKR / Interactive Brokers

港股策略:
  TradingView
  老虎证券 / Tiger Brokers
  富途 / Futu / moomoo
  长桥 / Longbridge / LongPort / lbkrs
  富途 / Moomoo 社区全量 IP-CIDR 与单主机规则

国内服务:
  Linear
  Wise / TransferWise
  Apple 部分服务
  香港虚拟银行相关域名
  Microsoft / Apple / App Store / ChinaMedia / ASN-CN 远程规则集
  GEOIP CN

国际服务:
  ProxyMedia 远程规则集
  Proxy 远程规则集
```

## 维护原则

```text
1. 特定服务优先写本地规则，避免被远程规则误分流。
2. 新加坡节点只表示出口节点池，当前默认用于 OCBC / IBKR 等金融服务。
3. 加密策略用于加密相关服务，默认走日本出口。
4. 港股策略默认走香港，用于 TradingView、富途、老虎证券、长桥等港股相关服务。
5. 富途 / Moomoo 规则稳定性优先，已全量导入社区 CIDR，接受一定误杀风险。
6. 所有地区节点池默认排除 1.5x 及以下、5x 及以上的已标注节点；未标注倍率的节点保留。
7. 香港节点池使用 url-test 优先低延迟；美国、日本、新加坡维持 fallback。
8. 默认出口保持美国，保证未命中流量优先可访问。
9. 增加新服务时，优先加 DOMAIN-SUFFIX，少用 DOMAIN-KEYWORD。
```
