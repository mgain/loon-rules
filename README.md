# loon-rules

Loon 用的分流规则集，自动同步自上游 Clash 规则。

## 规则

### Meta — `meta.list`

- 上游：[MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)（`meta` 分支）— `geo/geosite/classical/meta.yaml`
- 内容：Meta 系域名（Facebook、WhatsApp、Threads、Meta AI / Muse、Oculus 等）
- 当前版本：556 条规则（DOMAIN 2、DOMAIN-SUFFIX 554），上游最后发布 2026-11-09

### X — `x.list`

- 上游：[MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)（`meta` 分支）— `geo/geosite/classical/x.yaml`
- 内容：X 公司旗下域名（Twitter / X、x.com、twimg.com、t.co，以及 Grok、x.ai 等）
- 当前版本：28 条规则（DOMAIN-SUFFIX 28）

### Zoho — `zoho.list`

- 手写维护（MetaCubeX zoho.yaml 快照 13 条 + Zoho Mail 相关域名手写补 6 条）
- 内容：Zoho 全家桶（zoho.com、zoho.eu、zoho.in、zoho.com.au、zohostatic.com 等 13 条）与 Zoho Mail（zohomail.com 及 eu/in/com.au/jp 地区版、zoho.jp 日本数据中心）
- 当前版本：19 条规则（DOMAIN-SUFFIX 19）

### Crypto-US — `crypto-US.list`

- 手写维护，没有上游可同步（MetaCubeX、v2fly 等规则集里都没有这两个服务）
- 内容：Infini（infini.money，稳定币银行/虚拟卡）、Elios Pay（eliospay.com，自托管稳定币账户/卡）
- 当前版本：2 条规则（DOMAIN-SUFFIX 2）

### Crypto-EU — `crypto-EU.list`

- 手写维护，没有上游可同步
- 内容：Kraken（kraken.com、kraken.onl）、Krak（krak.app，Kraken 的 P2P 支付 App）、Bybit EU（bybit.eu，独立的 MiCA 平台）、Ether.fi（ether.fi，流动性质押 / Cash 卡）、Pulsar Finance（pulsar.finance，现为 Shotgun 交易终端）、Shotgun（shotgun.fun，Solana 交易终端）、MetaMask（metamask.io）、Infura（infura.io，MetaMask 默认 RPC 节点）
- 当前版本：9 条规则（DOMAIN-SUFFIX 9）

### Crypto-TW — `crypto-TW.list`

- 手写维护（Gate、Bybit、Binance、Trust Wallet 取自 MetaCubeX 上游快照，Bitget 手写）
- 内容：Gate（gate.io 等 8 条）、Bitget（bitget.com 及两个官网镜像 bitgetapp.com、bitgetapps.com）、Bybit 全球版（bybit.com 等 16 条；bybit.eu 在 crypto-EU 里）、Binance（45 条）、Trust Wallet（trustwallet.com）
- 当前版本：73 条规则（DOMAIN 4、DOMAIN-SUFFIX 69）

## 在 Loon 里用

```ini
[Remote Rule]
https://raw.githubusercontent.com/mgain/loon-rules/main/meta.list, policy=PROXY, tag=Meta, enabled=true
https://raw.githubusercontent.com/mgain/loon-rules/main/x.list, policy=PROXY, tag=X, enabled=true
https://raw.githubusercontent.com/mgain/loon-rules/main/zoho.list, policy=PROXY, tag=Zoho, enabled=true
https://raw.githubusercontent.com/mgain/loon-rules/main/crypto-US.list, policy=PROXY, tag=Crypto-US, enabled=true
https://raw.githubusercontent.com/mgain/loon-rules/main/crypto-EU.list, policy=PROXY, tag=Crypto-EU, enabled=true
https://raw.githubusercontent.com/mgain/loon-rules/main/crypto-TW.list, policy=PROXY, tag=Crypto-TW, enabled=true
```

把 `policy=PROXY` 换成你自己的策略组名。

## 自动更新

`.github/workflows/sync.yml` 每天 03:00 UTC 自动拉一次上游：

1. 取上游 Clash yaml `meta.yaml` 和 `x.yaml`（`payload:` 格式）
2. 经 `scripts/convert.py` 转成 Loon `.list` 格式（去掉 `payload:` 和每行开头的 `- `，只保留规则行）
3. 有变化就自动提交，没变化就不提交

也可以在仓库 Actions 页点 `Run workflow` 手动立即同步一次。

`zoho.list`、`crypto-US.list`、`crypto-EU.list` 和 `crypto-TW.list` 不参与自动同步，手动维护。

## 文件

- `meta.list` — Loon 规则文件（Meta）
- `x.list` — Loon 规则文件（X）
- `zoho.list` — Loon 规则文件（Zoho，手写维护）
- `crypto-US.list` — Loon 规则文件（Crypto-US，手写维护）
- `crypto-EU.list` — Loon 规则文件（Crypto-EU，手写维护）
- `crypto-TW.list` — Loon 规则文件（Crypto-TW，手写维护）
- `scripts/convert.py` — Clash yaml → Loon `.list` 转换脚本
- `.github/workflows/sync.yml` — 每日自动同步
