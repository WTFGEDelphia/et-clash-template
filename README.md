# et-clash-template

et（edgetunnel）订阅转换的 clash 通用模板，供 subconverter 作外部配置（SUBCONFIG）使用，clash 与 sing-box 共用同一模板。

## 文件

- `et-clash.ini` —— subconverter 外部配置：12 个代理组（PROXY 自动测速、🚀 节点选择、🌏 爱奇艺&哔哩哔哩、📺 动画疯、🎮 Steam 登录/下载、🎮 Steam 商店/社区、🌩️ Cloudflare、☁️ OneDrive、🎓学术网站、🇨🇳 国内网站、🛑 拦截广告、🐟 漏网之鱼），规则源为 [ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) 在线 list，转换时展开。
- `clash-base.yml` —— clash 基础设置（dns fake-ip、tun、sniffer 等），经 INI 的 `clash_rule_base` 注入 clash 输出；不影响 sing-box。

## 用法

et 配置里把 SUBCONFIG 设为：

```
https://raw.githubusercontent.com/WTFGEDelphia/et-clash-template/main/et-clash.ini
```

任意 subconverter 后端也可直接用：`/sub?target=clash&url=<订阅>&config=<上面的 URL>`（sing-box 把 target 换成 singbox）。

## 注意

- `clash-base.yml` 的 dns.nameserver-policy 使用 `geosite:cn,private,apple`，需要 mihomo 内核与 geodata；非 mihomo 客户端请删该段。
- tun 默认开启，不需要时在客户端关或改 `clash-base.yml`。
- 分组结构源自 sui 的 clash 模板，规则源致谢 ACL4SSR。

## Loopback.yaml：Clash Mi 给 SideStore 做本地回环

`Loopback.yaml` 是一份独立配置，不走订阅转换：它在 iPhone 上用 Clash Mi 的 TUN 建一个本地回环（loopback-address `10.7.0.1`），替代 LocalDevVPN，让 SideStore 能连上本机做 Refresh All。全部流量直连（`MATCH,DIRECT`），不经过任何代理节点。

为什么需要它：SideStore 原本依赖 [LocalDevVPN](https://github.com/jkcoxson/LocalDevVPN) 在本机建回环隧道，但它已于 2026 年 12 月 9–10 日被苹果从 App Store 全球下架，作者仓库 README 也明说已被移除——没下载过就再也装不回来（自签需要付费开发者账号的 VPN entitlement），已装的也别删。这份 Clash Mi 配置就是它的替代方案：同样的 10.7.0.1 回环，换个还在架的壳。SideStore 本体见 [wtfdelphia/SideStore](https://github.com/wtfdelphia/SideStore)（自用 fork，含登录与配对文件修复）。

### 导入 Clash Mi

在线导入地址（二选一，Clash Mi 里添加订阅/配置时粘贴）：

- GitHub 直连：`https://raw.githubusercontent.com/WTFGEDelphia/et-clash-template/main/Loopback.yaml`
- 代理加速：`https://gh-proxy.com/https://raw.githubusercontent.com/WTFGEDelphia/et-clash-template/main/Loopback.yaml`

也可以离线导入：

1. 把文件存到手机「文件」App，名字填 Loopback。
2. 选中 Loopback 配置，模式保持 Rule，打开顶部开关连接，允许添加 VPN 配置。

### 改 SideStore 设置

1. Settings → Connection Config：Use Local VPN 关掉，Device IP 填 `10.7.0.1`，RemotePair Port 填 `49152`（或留空），点 Confirm。
2. 从后台划掉 SideStore 再重新打开。
3. Settings → Health Check，四项全绿就可以 Refresh All 了。刷新时保持 Wi-Fi 开着、Clash Mi 连着。

如果 Health Check 里 Device Reachability 还是红的，按 [SideStore#1790](https://github.com/SideStore/SideStore/issues/1790) 的办法：重启一次 iPhone，再连 Clash Mi，然后回 SideStore 点一次 Confirm。
