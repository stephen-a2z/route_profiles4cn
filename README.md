# 中国大陆与局域网分流规则

维护一份 [rules.json](rules.json)，生成 Mihomo、sing-box、Throne、Surge、Loon、Shadowrocket、Quantumult X、Xray 和 v2rayN 的配置及规则集。

匹配顺序为 **Tailscale 进程直连（支持的客户端） → 局域网直连 → Tailscale 服务域名直连 → 指定域名走代理 → 国内域名及已知大陆 IP 直连 → 其余流量走代理**。局域网规则覆盖常见路由器入口、`.local`、`.lan`、`home.arpa`、私有 IPv4 和 IPv6、链路本地及组播地址。国内域名包含 `.cn`、`.中国` 和一组常用服务。GeoIP 数据来自客户端或 sing-box 的远程规则集，覆盖范围随数据库变化。

## 通过 GitHub Raw 导入

复制下表中的 Raw 地址，粘贴到客户端的远程配置或规则订阅入口。配置从 [`release` 分支的 `dist/`](https://github.com/stephen-a2z/route_profiles4cn/tree/release/dist) 发布。支持本地文件导入的客户端也可以先下载对应文件。

| 客户端 | GitHub Raw 地址 | 导入与合并方式 |
|---|---|---|
| Mihomo / Clash Meta | [mihomo.yaml](https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/mihomo.yaml) | 将 [mihomo-rules.yaml](https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/mihomo-rules.yaml) 的 `rules` 合入现有配置，改用已有策略组。Clash Meta 前端可按其配置覆写方式使用。 |
| sing-box（1.12+） | [sing-box.json](https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/sing-box.json) | 合入 [sing-box-route.json](https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/sing-box-route.json) 的 `route.rules`、`route.rule_set` 和 `route.final`，将 `direct`、`proxy` 对应到已有出站标签。保留已有 DNS 劫持、嗅探等前置动作。 |
| Throne | [throne-routing.json](https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/throne-routing.json) | 在「路由设置 → 路由 → 新建 → 远程配置档」粘贴 Raw URL，可命名为 **China and LAN Direct**。保存后从主窗口的「路由」菜单启用。代理流量使用正在运行的节点。 [Throne 路由说明](https://throneproj.github.io/zh/guides/routing/#远程配置档) |
| Surge | [surge.conf](https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/surge.conf) | 合入 `[Rule]`，或用 `RULE-SET,<Raw URL>,<策略>` 添加 [纯文本规则集](https://github.com/stephen-a2z/route_profiles4cn/tree/release/dist/rules/classical)。 |
| Loon | [loon.conf](https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/loon.conf) | 合入 `[Rule]`，或通过规则订阅添加 [纯文本规则集](https://github.com/stephen-a2z/route_profiles4cn/tree/release/dist/rules/classical) 并指定策略。 |
| Shadowrocket | [shadowrocket.conf](https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/shadowrocket.conf) | 导入到「配置」，选择自己的节点并将全局路由设为「配置」。也可以合入 `[Rule]`。 |
| Quantumult X | [quantumult-x.conf](https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/quantumult-x.conf) | 合入 `[filter_local]`，或用 `[filter_remote]` 订阅 [snippet](https://github.com/stephen-a2z/route_profiles4cn/tree/release/dist/rules/quantumult-x)，通过 `force-policy` 指定策略。 |
| Xray | [xray.json](https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/xray.json) | 下载文件供核心加载，或合入 [xray-routing.json](https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/xray-routing.json) 的 `routing`。运行环境需要包含 `geoip.dat`。 |
| v2rayN | [v2rayn-routing.json](https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/v2rayn-routing.json) | 在路由设置中从 URL 导入或下载后从文件导入。节点仍在 v2rayN 中选择。 |

带 SOCKS5 出站的示例配置使用 `127.0.0.1:1080`。启用前，将其换成自己可用的上游，或只合入规则并绑定已有节点或策略组。Throne、Shadowrocket 和 v2rayN 使用客户端中已有的代理出站。Mihomo 和 sing-box 示例提供本机 `127.0.0.1:7890` HTTP/SOCKS 入口，Xray 示例在该端口提供 SOCKS 入口。运行多个核心时给入口分配不同端口。

合并时保留已有的业务例外规则，去掉重复的兜底规则，并将 `MATCH` / `FINAL` 或最终代理出站放在最后。使用拆分订阅时，按 `lan-domains`、`lan-ip`、`tailscale-domain-direct`、`proxy`、`china-domains`、`china-ip` 的顺序添加。将 `proxy` 指向已有的代理策略，其余组设为直连。各客户端的本地规则和订阅规则优先级可能不同，需要严格保留生成顺序时直接合入完整规则段。

Tailscale 进程规则用于让客户端接管的 Tailscale 公网 UDP、控制面和中继流量走直连。Throne、sing-box、Mihomo 和 Surge Mac 的完整配置包含该规则。实际进程名取决于安装方式和系统版本，导入后请在连接日志中检查 Tailscale 流量是否命中 `direct` 或 `DIRECT`。服务域名规则覆盖 `tailscale.com`、`tailscale.io`、`ts.net` 及其子域名。

客户端首次下载 Raw 配置需要已有的连通路径。无法打开 Raw 时，可以先从可访问的设备下载到本地，再用文件导入。sing-box 完整配置还会从 Raw 拉取大陆 GeoIP 规则集，首次运行同样需要能访问该地址。

## 按类别复制规则集

按用途选择规则集，展开后使用代码块右上角的复制按钮。客户端需要分别指定对应策略，未命中时的兜底策略在客户端设置。

| 顺序 | 类别 | 策略 | 匹配内容 |
|---|---|---|---|
| 1 | [局域网域名](#lan-domains) | 直连 | 常见内网主机名和域名后缀 |
| 2 | [局域网 IP](#lan-ip) | 直连 | 私有、链路本地和组播网段 |
| 3 | [Tailscale 服务域名](#tailscale-domain-direct) | 直连 | Tailscale 控制面、中继及 tailnet 域名 |
| 4 | [代理例外](#proxy) | 代理 | 指定走代理的域名 |
| 5 | [国内域名](#china-domains) | 直连 | 国内域名及常见国内服务 |
| 6 | [中国大陆 IP](#china-ip) | 直连 | 根据目标 IP 的 GeoIP 数据匹配 |

完整路由配置见上方客户端入口。Mihomo 的纯文本规则集使用 `behavior: classical` 和 `format: text`，sing-box JSON 使用 `format: source`。各客户端的规则优先级和 DNS 解析方式可能不同，请检查实际命中结果。

<a id="lan-domains"></a>

<details>
<summary>局域网域名 · 直连</summary>

Surge / Loon / Mihomo classical

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/classical/lan-domains.list
```

Quantumult X

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/quantumult-x/lan-domains.snippet
```

sing-box（source）

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/sing-box/lan-domains.json
```

</details>

<a id="lan-ip"></a>

<details>
<summary>局域网 IP · 直连</summary>

Surge / Loon / Mihomo classical

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/classical/lan-ip.list
```

Quantumult X

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/quantumult-x/lan-ip.snippet
```

sing-box（source）

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/sing-box/lan-ip.json
```

</details>

<a id="tailscale-domain-direct"></a>

<details>
<summary>Tailscale 服务域名 · 直连</summary>

Surge / Loon / Mihomo classical

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/classical/tailscale-domain-direct.list
```

Quantumult X

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/quantumult-x/tailscale-domain-direct.snippet
```

sing-box（source）

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/sing-box/tailscale-domain-direct.json
```

</details>

<a id="proxy"></a>

<details>
<summary>代理例外 · 代理</summary>

Surge / Loon / Mihomo classical

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/classical/proxy.list
```

Quantumult X

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/quantumult-x/proxy.snippet
```

sing-box（source）

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/sing-box/proxy.json
```

</details>

<a id="china-domains"></a>

<details>
<summary>国内域名 · 直连</summary>

Surge / Loon / Mihomo classical

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/classical/china-domains.list
```

Quantumult X

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/quantumult-x/china-domains.snippet
```

sing-box（source）

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/sing-box/china-domains.json
```

</details>

<a id="china-ip"></a>

<details>
<summary>中国大陆 IP · 直连</summary>

Surge / Loon / Mihomo classical

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/classical/china-ip.list
```

Quantumult X

```text
https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/rules/quantumult-x/china-ip.snippet
```

sing-box / Throne（binary，由 SagerNet 独立维护）

```text
https://raw.githubusercontent.com/SagerNet/sing-geoip/rule-set/geoip-cn.srs
```

</details>

## 在路由器上使用

| 环境 | 接入方式 |
|---|---|
| OpenWrt / iStoreOS + OpenClash | 把 [Mihomo 规则段](https://raw.githubusercontent.com/stephen-a2z/route_profiles4cn/release/dist/mihomo-rules.yaml) 合入现有配置或覆写，替换 `RouteProxy` 为已有策略组，并将 `MATCH` 放在最后。 [OpenClash 覆写说明](https://github.com/vernesong/OpenClash/blob/master/.github/skills/openclash-user-guide/17-overwrite-module-examples.md) |
| HomeProxy / PassWall2 | 在插件的自定义分流中配置对应的域名和 IP 规则，由插件管理透明代理与 DNS。 [HomeProxy](https://github.com/immortalwrt/homeproxy) · [PassWall2 分流规则](https://github.com/Openwrt-Passwall/openwrt-passwall2/blob/main/luci-app-passwall2/luasrc/model/cbi/passwall2/client/shunt_rules.lua) |
| 品牌原厂固件 | 先确认固件是否支持对应插件或规则格式。只有普通 VPN 客户端入口的机型，可通过独立旁路由接入。 |

主路由或旁路由需要接管目标设备的流量。合入规则时保留现有节点、透明代理入口、本地 DNS 和防火墙隔离。启用 Fake-IP 时，将实际使用的局域网域名加入排除列表。先用一台设备验证路由器管理页或 NAS、国内网站和代理目标，再逐步扩大到其他设备。

## 国内物流、运营商、证券和交通

GitHub Actions 每次构建都会从 [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community) 拉取 `master`，记录上游提交号，并将快递物流、三大运营商、证券及基金、公共交通域名合入生成的国内直连规则。同一次生成和校验使用同一份上游数据。原有订阅地址可直接获取下一次发布的更新。

构建时展开上游的 `include`，排除标为 `@!cn`、`@ads`、`@telemetry` 的条目、港澳台后缀及明确的海外站点，并省略已被现有规则覆盖的条目。中国移动和菜鸟官网使用精确主机名，以避开同后缀下的香港测速和遥测地址。上游的 [MIT 许可](https://github.com/v2fly/domain-list-community/blob/master/LICENSE) 随构建产物一起发布。

## 银行 App 直连

国内域名规则补充了国有大行、股份制银行、城商行、民营银行、农商行、农信社及部分村镇银行的公开域名和手机银行平台。命中规则时，sing-box 和 Throne 会使用 `direct` 出站。银行的 `.cn` 域名已由通用后缀规则覆盖。银行名录和域名可参考[金融监管总局法人名单](https://www.nfra.gov.cn/cn/view/pages/governmentDetail.html?docId=1268142)、[新华财经银行目录](https://www.cnfin.com/?pid=21)、[360 银行网址目录](https://hao.360.com/sub/yinhang_website_nav.html)及 [Domain List Community 银行规则](https://github.com/v2fly/domain-list-community/blob/master/data/category-bank-cn)。

法人名单没有提供各家银行 App 的完整连接地址。遇到仍走代理的连接，可从客户端日志确认目标主机名，将银行自有域名加入 `china.domain_suffix`，或将已确认的第三方服务主机名加入 `china.domain`。修改后重新构建，导入配置并确认实际命中的出站。

## 内网和 DNS

已有配置优先使用规则合并方式，保留企业 VPN、本地 DNS、分流 DNS 和 TUN 排除项。遇到公司、学校或自建环境的专用域名时，在 `lan.domain` 添加完整主机名，或在 `lan.domain_suffix` 添加专用后缀。在 `lan.ip_cidr` 添加企业 VPN 或自建环境使用的其他网段。

路由直连依赖设备已有的网络路径和 DNS。完整示例保留系统 DNS，未开启 TUN、Fake-IP 或 DNS 劫持。已启用这些功能时，私有域名和 mDNS 仍需要通过本地解析及对应网络接口工作。IP 规则通常匹配已知的目标 IP。未列入规则的域名，即使解析结果是私有地址，也可能需要显式加入局域网域名组。Quantumult X 等客户端可能在评估 IP 规则时自行解析。

## 修改与验证

只需编辑并提交 [rules.json](rules.json)。推送到 `main` 或合并 PR 后，[GitHub Actions](https://github.com/stephen-a2z/route_profiles4cn/actions/workflows/verify.yml) 会生成全部配置，并在产物有变化时把 `dist/` 自动提交到 `release`。后续规则更新使用同一套 `/release/dist/` Raw 地址。远程订阅在客户端下次刷新时更新，本地导入或手动合并的配置需要重新导入或合并。

在 GitHub 网页上可直接用铅笔按钮编辑 `rules.json`，也可以提交 PR。工作流会校验 PR；合入 `main` 后才会发布配置。

如需在本地预览，先检出上游仓库，再使用 Python 3.9 或以上运行以下命令。已有上游副本时，可直接传入其中的 `data` 目录。

```sh
git clone --depth 1 --branch master https://github.com/v2fly/domain-list-community.git ../domain-list-community
python3 build.py --dlc-data ../domain-list-community/data
python3 build.py --dlc-data ../domain-list-community/data --check
```

真实节点地址、认证信息和组织内部域名请保存在本地配置中。

导入后可在客户端连接日志检查三类访问：路由器管理页或一个内网服务应命中直连，常用国内网站应命中直连，代理例外或未列入名单的境外网站应命中代理。

格式参考 [Mihomo](https://wiki.metacubex.one/en/config/rules/)、[sing-box](https://sing-box.sagernet.org/configuration/rule-set/)、[Surge](https://manual.nssurge.com/rules/ruleset.html)、[Loon](https://nsloon.app/docs/Rule/sub_rule/)、[Quantumult X](https://github.com/crossutility/Quantumult-X/blob/master/sample.conf)、[Xray](https://xtls.github.io/en/config/routing.html) 和 [v2rayN](https://github.com/2dust/v2rayN/wiki/Description-of-custom-routing-rules)。
