# Loon Peanut Rules

面向 [Loon](https://nsloon.app/) 的 **Peanut (`peanut.me`)** iOS / Web 钱包与虚拟卡分流规则集。

所有域名均基于 **Peanut 官方开源 iOS / Web 代码库 (`peanutprotocol/peanut-ui`)、线上 `Content-Security-Policy` 响应头、生产 JS Bundle、证书透明度 (`crt.sh`) 及 DNS / TLS / HTTP / WebSocket 实测** 整理。

## 规则版本选择

| 文件 | 定位 | 说明 |
| --- | --- | --- |
| `Peanut.list` | **推荐主力版** | 包含 Peanut 全部自有域名 + 登录/Passkey、智能账户 (`ZeroDev`)、法币出入金/跨链 (`Bridge`/`Manteca`/`Avenia`/`Rhino`)、ENS、GeoIP 回退与热更新 (`Capgo`)；**不含 KYC (`Sumsub`)、Apple Pay 绑卡 (`MeaWallet`) 及任何 Apple 域名** |
| `Peanut_Lite.list` | **纯净自有版** | 仅包含 Peanut / Squirrel Labs 自有域名与 S3 附件桶，零误伤其他 App |
| `Peanut_Full.list` | **完整全量版** | 在主力版基础上增加 KYC (`Sumsub`)、Apple Pay 绑卡 (`MeaWallet`)、推送 (`OneSignal`)、客服 (`Crisp`)、特性开关/崩溃上报 (`PostHog`/`Sentry`)、币价 (`CoinGecko`) 及所有实测存活的多链 RPC 节点 |

## 核心域名实测结果（2026-12-23）

### 自有域名

| 域名 | 实测状态 | 服务端 / 解析 | 用途 |
| --- | --- | --- | --- |
| `peanut.me` | `HTTP 200` | Vercel (`216.150.1.1`) | 主站、Passkey RP (`webcredentials:peanut.me`)、Universal Links、PostHog `/relay` |
| `www.peanut.me` | `HTTP 308` | Vercel → `https://peanut.me/` | 主站跳转 |
| `api.peanut.me` | `HTTP 200` / `WSS 101` | Cloudflare → Render | 核心 REST API、WebSocket、`/passkeys`、`/rain/cards/...`、`/healthz` |
| `open.peanut.me` | `HTTP 302` | Cloudflare → `https://peanut.me/app` | iOS Universal Links (`applinks:open.peanut.me`) 与归因跳转 |
| `docs.peanut.me` | `HTTP 308` | Vercel → `https://peanut.me/en/help` | 帮助中心 |
| `status.peanut.me` | `HTTP 301` | Cloudflare → `https://peanut.me/en/status` | 服务状态页 |
| `support.peanut.me` | `HTTP 301` | Cloudflare → `https://peanut.me/home?support=open` | 客服入口 |
| `split.peanut.me` | `HTTP 308` | `37.27.67.44` → `https://peanutsplit.com/` | Peanut Split 跳转 |
| `assets.peanut.me` | `HTTP 404 (/)` | Cloudflare | 静态资源子域（活跃解析） |
| `staging.peanut.me` | `HTTP 200` | Vercel | 测试环境 Web |
| `api.staging.peanut.me` | `HTTP 200` | Cloudflare | 测试环境 API |
| `email.mail.peanut.me` | `HTTP 404 (/)` | `34.102.239.211` | 邮件追踪链接 |
| `peanut.to` / `www.peanut.to` | `HTTP 301` | `89.106.200.1` → `https://peanut.me` | 旧版短链域跳转 |
| `peanutsplit.com` | `HTTP 200` | `37.27.67.44` | Peanut Split 独立服务 |
| `squirrellabs.dev` | `HTTP 200` | GitHub Pages | 开发商 Squirrel Labs 官网 |
| `peanut-notes.s3.eu-north-1.amazonaws.com` | `HTTP 403 (/)` | Amazon S3 | 交易备注/附件存储桶（CSP 白名单） |

### 关键第三方依赖（均实测存活）

- **智能钱包 AA Bundler/Paymaster**：`rpc.zerodev.app`
- **KYC 实名认证**：`*.sumsub.com`（`api.sumsub.com`、`static.sumsub.com`、`wss://*.sumsub.com`）
- **出入金 / 支付 / Apple Pay 绑卡**：`*.bridge.xyz`、`*.manteca.dev`、`mpago.la`、`app.avenia.io`、`api.rhino.fi`、`*.meawallet.com`
- **ENS / 地理位置 / iOS 热更新**：`api.justaname.id`、`ipapi.co`、`*.capgo.app`

## 在 Loon 中添加

在 Loon App 中进入 **配置 → 分流规则 → 远程规则 → 添加**，直接粘贴以下任意 Raw URL（**推荐使用主力版 `Peanut.list`**）：

- **主力版（推荐）**：
  `https://raw.githubusercontent.com/qq2292228620-svg/loon-peanut-rules/main/Peanut.list`
- **纯净版（仅自有域名）**：
  `https://raw.githubusercontent.com/qq2292228620-svg/loon-peanut-rules/main/Peanut_Lite.list`
- **全量版（含推送/客服/统计/多链 RPC）**：
  `https://raw.githubusercontent.com/qq2292228620-svg/loon-peanut-rules/main/Peanut_Full.list`

或者直接在 Loon 配置文件 `[Remote Rule]` 段落中添加：

```ini
[Remote Rule]
https://raw.githubusercontent.com/qq2292228620-svg/loon-peanut-rules/main/Peanut.list, policy=Peanut, tag=Peanut, enabled=true
```

> 建议为 Peanut 绑定固定地区的低风控节点，避免 KYC（Sumsub）、虚拟卡与银行出入金（Bridge/Manteca）因 IP 地区跳变触发风控。
