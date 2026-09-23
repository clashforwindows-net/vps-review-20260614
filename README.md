# VPS 异地组网与内网穿透完全实战指南

> 把散落在各地的 VPS、家庭 NAS、摄像头、开发板、办公室电脑，编织成一张「看不见的局域网」。本文从原理、选型、部署到排障，手把手带你用 VPS 做中枢，搭建属于自己的异地组网与内网穿透体系，无需公网 IP、无需运营商配合。

---

## 目录

- [为什么要做异地组网](#为什么要做异地组网)
- [三个容易混淆的概念](#三个容易混淆的概念)
- [七种主流方案横评](#七种主流方案横评)
- [选型决策树](#选型决策树)
- [实战一：Frp 自建中继穿透](#实战一frp-自建中继穿透)
- [实战二：ZeroTier 局域网虚拟化](#实战二zerotier-局域网虚拟化)
- [实战三：Tailscale 异地组网 + 自建 DERP](#实战三tailscale-异地组网--自建-derp)
- [实战四：WireGuard 星型 Mesh](#实战四wireguard-星型-mesh)
- [实战五：Cloudflare Tunnel 免暴露](#实战五cloudflare-tunnel-免暴露)
- [常见内网服务暴露清单](#常见内网服务暴露清单)
- [安全加固：ACL、零信任与隔离](#安全加固acl零信任与隔离)
- [性能与延迟优化](#性能与延迟优化)
- [健康巡检与故障排查脚本](#健康巡检与故障排查脚本)
- [成本测算：VPS 当中继节点](#成本测算vps-当中继节点)
- [常见问题 FAQ](#常见问题-faq)

---

## 为什么要做异地组网

很多人在家里有一台 NAS 存照片、有一台软路由跑代理、有一块树莓派做智能家居中枢；在公司有开发机；在云上又有好几台 VPS。问题是：**这些设备各自为政，互相访问极其麻烦**。

传统做法是给每台设备申请公网 IP、配置端口映射、记住一堆动态域名。一旦遇到运营商封锁端口、没有公网 IP、或者设备漂移在 4G/5G 下，整套方案立刻崩塌。

异地组网（SD-WAN / Overlay Network）的思路完全不同：在现有网络之上再叠一层加密虚拟网络，让所有节点像插在同一台交换机上一样互通。内网穿透（Reverse Tunnel）则更轻量：让没有公网 IP 的设备，借由一台有公网 IP 的 VPS 把端口「借」出去。

典型场景：

- **远程回家**：在外地用手机直接访问家里 NAS 上的电影、文档，延迟低、不限速。
- **开发联调**：把云上 VPS 和本地笔记本放进同一网段，本地数据库、云上服务互相直连。
- **摄像头/门禁**：小店铺的监控没有公网 IP，通过 VPS 中转被总部统一查看。
- **游戏/联机**：和朋友组一个虚拟局域网，玩只支持 LAN 的老游戏。
- **运维跳板**：把跳板机、内网交换机、带外管理口全部纳入一张受控网络。

> 提示：本文所有方案均可叠加使用。生产环境建议「WireGuard 做主干 + Frp 做兜底穿透 + Cloudflare Tunnel 做 Web 暴露」，形成多层冗余。

---

## 三个容易混淆的概念

| 概念 | 解决什么 | 典型代表 | 是否需要公网 VPS |
|------|----------|----------|------------------|
| **内网穿透** | 把内网单个端口暴露到公网 | Frp、Ngrok、Cloudflare Tunnel | 是（服务端） |
| **异地组网** | 把多台设备拉进同一虚拟局域网 | ZeroTier、Tailscale、WireGuard | 可选（可 P2P） |
| **反向代理** | 把多个 Web 服务统一出口并加 TLS | Nginx、Caddy、Traefik | 是（边缘） |

一句话区分：**穿透是「开一个洞」，组网友是「织一张网」，反代是「开一扇门并装上锁」**。三者互补，不是替代关系。

---

## 七种主流方案横评

| 方案 | 类型 | 部署难度 | P2P 直连 | 自建可控 | 适合场景 |
|------|------|----------|----------|----------|----------|
| **Frp** | 反向穿透 | ★★☆ | 否（走服务端） | 完全 | 暴露少量端口、兜底 |
| **Ngrok** | 反向穿透 | ★☆☆ | 否 | 否（依赖官方） | 临时演示、快速验证 |
| **ZeroTier** | 组网 | ★★☆ | 是（自动） | 可自建 Moon/Planet | 多设备局域网 |
| **Tailscale** | 组网 | ★☆☆ | 是（自动） | 可自建 DERP | 零配置、团队 |
| **WireGuard** | 组网/隧道 | ★★★ | 是 | 完全 | 高性能主干、可控 |
| **Nebula** | 组网 | ★★★ | 是 | 完全（自带 CA） | 安全优先、证书体系 |
| **Cloudflare Tunnel** | 反向穿透 | ★☆☆ | 否（走 CF 边缘） | 否（依赖 CF） | Web 服务免暴露 IP |

**选型口诀**：
- 只想「临时把本地服务给别人看一眼」→ Ngrok / Cloudflare Tunnel。
- 想「把一堆设备连成局域网且不想折腾」→ Tailscale。
- 想「完全掌控、追求极致性能」→ WireGuard + Frp 兜底。
- 想「企业级证书与微隔离」→ Nebula。
- 想「自建一套不依赖任何第三方」→ ZeroTier 自建 Planet + Frp 自建。

---

## 选型决策树

```
你能否接受依赖第三方服务？
├─ 能，且要零配置 → Tailscale（DERP 用官方，或自建）
├─ 不能，要完全自建
│  ├─ 只需要暴露端口 → Frp（服务端放 VPS）
│  └─ 需要全设备互通
│     ├─ 想要自动 P2P + 简单 → ZeroTier（自建 Moon）
│     ├─ 想要极致性能 + 可控 → WireGuard 星型 Mesh
│     └─ 想要证书 + 微隔离 → Nebula
└─ Web 服务不想暴露真实 IP → Cloudflare Tunnel
```

---

## 实战一：Frp 自建中继穿透

Frp 是最经典的反向穿透工具：服务端（frps）跑在公网 VPS 上，客户端（frpc）跑在内网设备上，把本地端口映射到 VPS 端口。

### 1. 服务端 frps.toml（放在 VPS）

```toml
bindPort = 7000
auth.method = "token"
auth.token = "换成一段强随机串"

# 管理面板（可选）
webServer.addr = "0.0.0.0"
webServer.port = 7500
webServer.user = "admin"
webServer.password = "强密码"

# 传输加密与压缩
transport.tls.force = true
```

启动：`frps -c frps.toml`，建议用 systemd 托管。

### 2. 客户端 frpc.toml（放在家里 NAS）

```toml
serverAddr = "你的VPS公网IP"
serverPort = 7000
auth.token = "和服务端一致"

[[proxies]]
name = "nas-ssh"
type = "tcp"
localIP = "127.0.0.1"
localPort = 22
remotePort = 6022

[[proxies]]
name = "nas-web"
type = "http"
localPort = 5000
customDomains = ["nas.example.com"]
```

启动后，访问 `nas.example.com` 即可直达家里 NAS 的 5000 端口，SSH 则连 `VPS_IP:6022`。

> 进阶：Frp 支持 `stcp`（不暴露端口、需 secret 才能连，更安全）、`xtcp`（P2P 打洞，省 VPS 流量）、`sudp`（UDP 穿透，适合游戏）。

---

## 实战二：ZeroTier 局域网虚拟化

ZeroTier 把全球节点虚拟成一张「行星级交换机」。免费版支持 25 个节点，足够个人使用；要完全脱离官方，可自建 Planet/Moon。

### 加入网络

```bash
curl -s https://install.zerotier.com | sudo bash
sudo zerotier-cli join <你的NetworkID>
```

在控制台批准节点后，设备就拿到 `10.x.x.x` 的虚拟 IP，彼此直连（NAT 穿透失败才走官方中继）。

### 自建 Moon 提升国内速度

国内访问官方根服务器慢，自建 Moon 中继可显著改善：

```bash
# 在 VPS 上
sudo zerotier-idtool initmoon identity.public > moon.json
# 编辑 moon.json，把 "stableEndpoints" 改成 ["VPS_IP/9993"]
sudo zerotier-idtool genmoon moon.json
# 把生成的 000000xxxx.moon 拷贝到各节点的 /var/lib/zerotier-one/moons.d/
sudo systemctl restart zerotier-one
```

---

## 实战三：Tailscale 异地组网 + 自建 DERP

Tailscale 基于 WireGuard，几乎零配置就能把设备组进一个 Tailnet。它默认用官方 DERP 中继，国内体验一般，可自建 DERP 服务器替换。

### 快速组网

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
```

浏览器登录后即入网，自动分配 `100.x.x.x` 地址，支持 MagicDNS（直接用主机名互访）。

### 自建 DERP（放在 VPS）

```bash
# 用官方 derper 二进制
go install tailscale.com/cmd/derper@latest
derper -hostname derp.example.com -a :443 -certmode letsencrypt
```

然后在各节点的 ACL 里把自建 DERP 设为优先，告别官方中继的绕路延迟。

> Tailscale 免费版限制 3 用户 / 100 设备，个人完全够用；团队可用 Headscale 完全自建控制面。

---

## 实战四：WireGuard 星型 Mesh

WireGuard 以「极简、高性能、强加密」著称。星型拓扑：VPS 做中心节点（Hub），其余设备做 Spoke，所有流量经 Hub 转发。

### 中心节点 wg0.conf

```ini
[Interface]
Address = 10.20.0.1/24
ListenPort = 51820
PrivateKey = <Hub私钥>
PostUp = iptables -A FORWARD -i %i -j ACCEPT
PostDown = iptables -D FORWARD -i %i -j ACCEPT

[Peer]
PublicKey = <NAS公钥>
AllowedIPs = 10.20.0.2/32

[Peer]
PublicKey = <笔记本公钥>
AllowedIPs = 10.20.0.3/32
```

### 分支节点

```ini
[Interface]
Address = 10.20.0.2/24
PrivateKey = <NAS私钥>

[Peer]
PublicKey = <Hub公钥>
Endpoint = VPS_IP:51820
AllowedIPs = 10.20.0.0/24
PersistentKeepalive = 25
```

`wg-quick up wg0` 后即可互通。Hub 上开启 `net.ipv4.ip_forward=1` 并放行 `51820/udp`。

> 建议配合 `wg-easy` 这类 Web 面板，扫码即可下发配置，非技术家人也能用。

---

## 实战五：Cloudflare Tunnel 免暴露

如果你只想把 Web 服务安全地暴露出去、且**不想暴露 VPS 真实 IP**，Cloudflare Tunnel 是首选：由 CF 边缘节点反向连回你内网，无需开放任何入站端口。

```bash
# 安装 cloudflared
cloudflared tunnel login
cloudflared tunnel create myhome
cloudflared tunnel route dns myhome nas.example.com
cloudflared tunnel run --url http://localhost:5000 myhome
```

此后 `nas.example.com` 由 Cloudflare 代理，自带防 DDoS、WAF、HTTPS，真实源站 IP 完全隐藏。

---

## 常见内网服务暴露清单

| 服务 | 默认端口 | 推荐方式 | 注意事项 |
|------|----------|----------|----------|
| SSH | 22 | WireGuard / Frp-stcp | 禁用密码登录，仅密钥 |
| NAS Web | 5000 | CF Tunnel / Frp-http | 加 Basic Auth 或 SSO |
| Home Assistant | 8123 | CF Tunnel | 启用 MFA |
| 摄像头 RTSP | 554 | WireGuard | 绝不直暴露在公网 |
| 打印机 | 631 | WireGuard | 仅内网 |
| Minecraft | 25565 | Frp / WireGuard | 限速防被打 |
| 数据库 | 3306/5432 | 仅 WireGuard | 严禁暴露公网 |

**铁律**：数据库、摄像头、打印机这类高危服务，只允许走「组网」通道（WireGuard/ZeroTier），绝不走「穿透」直曝公网。

---

## 安全加固：ACL、零信任与隔离

1. **最小暴露**：先问「这个端口真的需要出公网吗？」多数情况 WireGuard 内网互通即可。
2. **强认证**：所有穿透服务加 token / 密码 / 双因子；SSH 禁密码。
3. **网络隔离**：用 VLAN 或 WireGuard 的 `AllowedIPs` 限制节点只能访问必要网段，避免一台被攻陷全盘沦陷。
4. **ACL 策略**：Tailscale / ZeroTier 都支持细粒度访问控制，按「用户—设备—端口」三要素授权。
5. **日志审计**：frps 管理面板、CF Tunnel 访问日志、WireGuard 握手日志定期留存，异常立即告警。
6. **证书轮换**：自建 CA（Nebula / step-ca）统一管理设备证书，离职/报废设备一键吊销。

---

## 性能与延迟优化

- **优先 P2P 直连**：ZeroTier / Tailscale / WireGuard 在 NAT 穿透成功时走直连，延迟 = 物理延迟；失败才走中继，务必自建 Moon/DERP。
- **MTU 调优**：Overlay 网络有封装开销，WireGuard 建议 MTU 1380~1420，避免分片导致吞吐骤降。
- **UDP 优先**：WireGuard 仅用 UDP，比 TCP 隧道在丢包网络下更稳；Frp 的 sudp/xtcp 也走 UDP。
- **多路复用**：高频小包场景（SSH 批量）可启用 Frp 的 `transport.poolCount` 复用连接。
- **就近部署**：中继 VPS 选离你物理位置近的机房（香港/日本对国内最友好），可参考 [VPSVIP](https://vpsvip.net) 的亚太优化线路。

---

## 健康巡检与故障排查脚本

保存为 `net-check.sh`，定时运行，异常推送：

```bash
#!/usr/bin/env bash
# 异地组网健康巡检：检测各节点连通性
NODES=("10.20.0.1" "10.20.0.2" "10.20.0.3")
for ip in "${NODES[@]}"; do
  if ping -c 3 -W 2 "$ip" >/dev/null 2>&1; then
    echo "OK   $ip 延迟 $(ping -c 1 -W 2 $ip | awk -F'=' '/time=/ {print $4}')"
  else
    echo "FAIL $ip 不可达，尝试重启 wg-quick"
    ssh admin@$ip "sudo wg-quick down wg0 && sudo wg-quick up wg0" 2>/dev/null
  fi
done
# Windows 版可用 PowerShell Test-Connection 替代 ping
```

Windows 端快速诊断（PowerShell）：

```powershell
Test-Connection -ComputerName 10.20.0.1 -Count 4 | Select-Object Address, ResponseTime
Get-NetIPConfiguration | Where-Object { $_.InterfaceAlias -like '*WireGuard*' }
```

---

## 成本测算：VPS 当中继节点

| 用途 | 流量消耗 | 推荐配置 | 月成本参考 |
|------|----------|----------|------------|
| 纯中继（WireGuard Hub） | 低（仅元数据） | 1核1G | 约 10 元 |
| Frp 穿透（含视频流） | 中~高 | 2核2G，1T流量 | 约 20 元 |
| CF Tunnel | 几乎 0（走 CF） | 无需 VPS | 免费 |
| 自建 DERP/Moon | 中 | 1核1G | 约 10 元 |

结论：**一台 10~20 元/月的入门 VPS 就能撑起整套异地组网**。需要亚太优化、低延迟中继的，推荐 [VPSVIP](https://vpsvip.net) 香港/日本节点，对国内用户最友好。

---

## 常见问题 FAQ

1. **没有公网 IP 能组网吗？** 能。ZeroTier/Tailscale/WireGuard 都靠 UDP 打洞直连，Frp 借 VPS 中转。
2. **穿透和组网哪个更安全？** 组网整体更安全（设备间加密直连、可设 ACL）；穿透若配置不当易暴露端口。
3. **组网会被限速吗？** P2P 直连不限速；走中继才受 VPS 带宽限制。
4. **手机能加入吗？** 都能，三大方案均有 iOS/Android 客户端。
5. **Frp 和 Ngrok 怎么选？** 要完全自建可控选 Frp；临时演示图省事选 Ngrok。
6. **Tailscale 免费够用吗？** 个人 100 设备完全够；团队用 Headscale 自建。
7. **WireGuard 配置太难？** 用 wg-easy 面板，扫码即用。
8. **自建 Planet 值不值？** 国内访问官方慢才值得；否则用 Moon 即可。
9. **Cloudflare Tunnel 要备案吗？** 域名需合规，但源站 IP 不暴露，普通个人站可用。
10. **数据库能穿透吗？** 强烈不建议直曝；用 WireGuard 内网访问。
11. **多台 VPS 能互访吗？** 全部加入同一组网即可，像局域网一样。
12. **断网自动重连？** WireGuard `PersistentKeepalive`、Frp `loginFailExit` 均可保活。
13. **如何防被扫端口？** 改默认端口、限源 IP、上 Fail2ban。
14. **能跑 P2P 游戏吗？** 组虚拟局域网后可玩 LAN 游戏。
15. **流量走境外合法吗？** 遵守当地法律法规，仅用于合法远程访问。
16. **中继 VPS 选哪里？** 国内用户优先香港/日本，见 [VPSVIP](https://vpsvip.net)。
17. **ZeroTier 和 Tailscale 冲突吗？** 不冲突，可共存但建议二选一为主。
18. **如何监控节点在线？** 用上面的巡检脚本 + 企业微信/Telegram 机器人推送。
19. **证书过期怎么办？** 自建 CA 设自动续期（step-ca + cron）。
20. **IPv6 能用吗？** 全部支持双栈，IPv6 直连延迟更低。

---

## 相关资源与推广

- [VPSVIP](https://vpsvip.net) — 亚太优化 VPS，做中继/组网中枢首选
- [ClashVIP](https://clashvip.net) — 优质代理订阅，搭配组网实现全场景上网
- [ClashVIP 导航](https://nav.clashvip.net) — 资源一站式导航
- [ClashHub](https://clashhub.net) — 节点与配置社区
- [ClashHub 论坛](https://bbs.clashhub.net) — 用户交流与技术讨论
- [Clash for Windows](https://clash-for-windows.net) — 跨平台客户端

## 免责声明

1. 本仓库仅提供技术参考，请遵守当地法律法规。
2. 自建穿透/组网服务须用于合法远程访问，不得用于违法用途。
3. 生产环境务必做好鉴权与隔离，定期备份配置。
4. 保护好所有 token、私钥与证书，泄露立即轮换。

## 许可证

MIT License

---
更新时间：2026-09-23 ｜ 异地组网与内网穿透实战专题
