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
