# 把一台 VPS 变成代理节点 —— 通用部署 SOP

> 面向执行者（人或 AI agent）。按顺序做，每步都有验证命令；验证不过就停下看第 11 节，不要靠猜。
> 全流程约 20 分钟。本文以 **Debian 12 + sing-box 1.14.7** 为基准，Ubuntu 22.04/24.04 同样适用。

---

## 0. 开工前必须问清楚的 4 件事

| 问题 | 为什么决定架构 |
|---|---|
| **主力上网网络是电信/联通/移动？** | 移动对非白名单 UDP 最激进（部分省份直接 50% 丢包）。若主力是移动，**必须**有 TCP 协议做主用，Hysteria2 只能当备用 |
| **有没有域名，能不能解析到这台机？** | 没有域名 → 用不了 Hysteria2 / AnyTLS（都要证书），只能走 REALITY 或 ShadowTLS |
| **服务器线路是什么？** | CN2 GIA / 软银 / IEPL 是好线；AS979 之类的性价比线路晚高峰必绕，这是物理瓶颈，软件调不好 |
| **这台机现在跑着什么？** | 已有 nginx/宝塔/面板占着 443 的话，必须先处理端口冲突（见 2.5） |

**默认推荐（90% 场景适用）**：
- 主用 **VLESS + Vision + REALITY**（TCP 443）—— 免证书、抗主动探测、客户端覆盖最广
- 备用 **Hysteria2**（UDP 443，需域名证书）—— 丢包线路上表现最好

只做一个也行。**只做一个就选 REALITY**，它的适用面最广。

---

## 1. 服务器体检

SSH 登录后先摸清底细，别急着装东西。

```bash
# 系统与资源
cat /etc/os-release | head -3
nproc; free -m; df -h /; uname -m

# 是否 KVM（OpenVZ/LXC 改不了内核参数，BBR 开了也白开）
systemctl status systemd-detect-virt --no-pager 2>/dev/null
virt-what 2>/dev/null || echo "virt-what 未装"

# 端口占用（重点看 443）
ss -tlnp | grep -E ':443|:80'
ss -ulnp | grep ':443'

# 是否已有代理在跑
systemctl list-units --type=service --state=running | grep -Ei 'xray|v2ray|sing-box|hysteria|clash|trojan'

# 当前拥塞控制算法
sysctl net.ipv4.tcp_congestion_control net.core.default_qdisc
```

**判读**：
- `nproc` ≥ 1、内存 ≥ 512MB 即可。**内存 < 1GB 且无 swap 的话，务必先加 swap**（见 2.2），否则编译或并发时会 OOM
- 443 已被占用 → 记下占用者，走到 2.5
- 已有旧代理 → 先按 2.6 备份并停掉，避免端口打架

---

## 2. 系统准备

### 2.1 开 BBR

```bash
cat > /etc/sysctl.d/99-bbr.conf <<'EOF'
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
EOF
sysctl --system

# 验证：两个值都要对上
sysctl net.ipv4.tcp_congestion_control net.core.default_qdisc
```

若不生效（多半是 OpenVZ/LXC 或第三方内核），说明 `tcp_bbr` 模块缺失，跳过即可——不影响代理能用，只影响 TCP 大吞吐。

### 2.2 加 swap（内存 < 1GB 时强烈建议）

```bash
if [ ! -f /swapfile ]; then
  fallocate -l 2G /swapfile || dd if=/dev/zero of=/swapfile bs=1M count=2048
  chmod 600 /swapfile
  mkswap /swapfile
  swapon /swapfile
  echo '/swapfile none swap sw 0 0' >> /etc/fstab
  echo 'vm.swappiness = 10' > /etc/sysctl.d/99-swap.conf
  sysctl --system
fi
free -m | grep -i swap
```

### 2.3 时间同步（REALITY 对时间差敏感）

```bash
timedatectl set-ntp true 2>/dev/null
systemctl enable --now systemd-timesyncd 2>/dev/null || systemctl enable --now chronyd 2>/dev/null
timedatectl | grep -E 'System clock synchronized|Time zone'
```

`System clock synchronized: yes` 才行。差超过 60 秒 REALITY 会握手失败。

### 2.4 防火墙

```bash
# 有 ufw 就用 ufw；没有就用 iptables/nftables 或云厂商安全组
ufw allow 22/tcp
ufw allow 443/tcp
ufw allow 443/udp        # 只有用 Hysteria2 才需要
ufw --force enable
ufw status verbose
```

> **云厂商（阿里云/腾讯云/Oracle/AWS）还有一层安全组**，控制台里也要放行 443 TCP（和 UDP）。这一步经常被忘，症状是"本地连不上、服务器上看着一切正常"。

### 2.5 443 端口被 nginx/宝塔占用怎么办

三条路，按代价从低到高：

```bash
# 方案 A：让 nginx 只保留 80（推荐，域名还能正常访问）
#   编辑 /etc/nginx/conf.d/*.conf 和 sites-enabled/*，删掉或注释 listen 443 的 server 块
nginx -t && systemctl reload nginx || systemctl stop nginx

# 方案 B：nginx 用 stream 模块做四层转发（仅当必须保留 443 上的网站）
#   见 nginx 官方 stream + ssl_preread 文档；能转发 REALITY，配置略复杂

# 方案 C：代理换非 443 端口
#   不推荐 —— 非 443 端口显著提高被 GFW 阻断的概率（Xray 官方原话）
```

**证书续期要保留 80**：Let's Encrypt 的 HTTP-01 验证走 80 端口。所以 nginx 留着监听 80 是最省事的做法，443 让给代理。

### 2.6 有旧代理先备份再清

```bash
TS=$(date +%Y%m%d-%H%M%S)
mkdir -p /root/proxy-backup/$TS
for f in /etc/xray /opt/xray /etc/sing-box /etc/v2ray; do
  [ -e "$f" ] && cp -a "$f" /root/proxy-backup/$TS/ 2>/dev/null
done
systemctl list-units --type=service | grep -Eo 'xray[A-Za-z-]*\.service|sing-box\.service|v2ray\.service' | while read s; do
  systemctl stop "$s"; systemctl disable "$s" 2>/dev/null; cp /etc/systemd/system/"$s" /root/proxy-backup/$TS/ 2>/dev/null
done
echo "备份在 /root/proxy-backup/$TS"
```

---

## 3. 装 sing-box

```bash
curl -fsSL https://sing-box.app/install.sh | sh
sing-box version
```

**不要**去 GitHub Releases 下 zip：国内网络对 `objects.githubusercontent.com` 经常超时，官方 install.sh 走 apt 源更稳。

装出来是 systemd 服务 `sing-box.service`，配置在 `/etc/sing-box/config.json`，二进制 `/usr/bin/sing-box`。

> 需要 beta 版才用 `install.sh --beta`。**生产别用 alpha**（比如 1.15.0-alpha 才有的 MASQUE）。

---

## 4. 生成凭据

```bash
# REALITY 的 x25519 密钥对 —— 输出 PrivateKey 和 PublicKey
sing-box generate reality-keypair

# 客户端 UUID
sing-box generate uuid

# REALITY short_id：8 字节的偶数字节 hex（16 个字符）
sing-box generate rand --hex 8

# Hysteria2 密码：24 字节 base64
sing-box generate rand --base64 24
```

把四个值记下来：

| 字段 | 用在哪 |
|---|---|
| `PrivateKey` | 服务端 `reality.private_key` |
| `PublicKey` | 客户端 `reality.public_key`（也叫 `password`） |
| `UUID` | 服务端 + 客户端 `users[].uuid` |
| `short_id` | 服务端 + 客户端 `short_id` |
| `密码` | Hysteria2 服务端 + 客户端 |

---

## 5. 写服务端配置

### 5.1 先挑 REALITY 的 handshake.target

这是 REALITY 最关键的一步，选错了等于白干。

**四条硬规则**：
1. 必须支持 **TLS 1.3** 和 **HTTP/2**
2. 必须**不是你自己的域名**（借用别人的站，同 ASN 更好——官方建议）
3. **不能在国内被墙**（否则 GFW 一看 SNI 就知道异常）
4. 站点要稳定，别选小站或经常换 CDN 的站

```bash
# 验证候选目标（换成你要试的域名）
openssl s_client -connect www.apple.com:443 -servername www.apple.com -alpn h2 </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
# 期望：TLSv1.3 握手成功，ALPN 协商出 h2，证书 issuer 是正经 CA
```

可用目标举例：`www.apple.com`、`www.microsoft.com`（官方点名不推荐，因为被用滥了）、`www.cloudflare.com`、`www.amazon.com`、`www.samsung.com`。

> **千万别选** `www.microsoft.com`。Xray 启动日志会直接警告：`REALITY: Choosing "www.microsoft.com" as the target will increase the likelihood of your server's IP being blocked by the GFW`。

### 5.2 写配置

```bash
mkdir -p /etc/sing-box/cert
cat > /etc/sing-box/config.json <<'EOF'
{
  "log": { "level": "warn", "timestamp": true },
  "inbounds": [
    {
      "type": "vless",
      "tag": "vless-in",
      "listen": "::",
      "listen_port": 443,
      "users": [
        { "uuid": "<UUID>", "flow": "xtls-rprx-vision" }
      ],
      "tls": {
        "enabled": true,
        "server_name": "<REALITY_TARGET>",
        "reality": {
          "enabled": true,
          "handshake": { "server": "<REALITY_TARGET>", "server_port": 443 },
          "private_key": "<PRIVATE_KEY>",
          "short_id": ["<SHORT_ID>"]
        }
      }
    }
  ],
  "outbounds": [{ "type": "direct", "tag": "direct" }]
}
EOF
```

要加 Hysteria2，把第二个 inbound 插进 `inbounds` 数组（注意逗号）：

```json
{
  "type": "hysteria2",
  "tag": "hy2-in",
  "listen": "::",
  "listen_port": 443,
  "users": [{ "password": "<HY2_PASSWORD>" }],
  "ignore_client_bandwidth": false,
  "masquerade": "https://www.bing.com/",
  "tls": {
    "enabled": true,
    "server_name": "<YOUR_DOMAIN>",
    "alpn": ["h3"],
    "min_version": "1.3",
    "certificate_path": "/etc/sing-box/cert/fullchain.pem",
    "key_path": "/etc/sing-box/cert/privkey.pem"
  }
}
```

**关键点**：
- TCP 443 和 UDP 443 可以同时监听，互不冲突（一个是 TCP，一个是 QUIC over UDP）
- `flow: "xtls-rprx-vision"` 必须和客户端一致，否则能连上但没流量
- **sing-box 配置不支持注释**，写纯 JSON
- Hysteria2 的 `ignore_client_bandwidth: false` 表示尊重客户端的带宽声明；客户端那边填**真实带宽**，填虚了 brutal 拥塞控制会硬发，反而更卡

### 5.3 证书（只有 Hysteria2 需要）

```bash
# 用 acme.sh（standalone 模式要占 80 端口）
curl -fsSL https://get.acme.sh | sh -s email=you@example.com
~/.acme.sh/acme.sh --set-default-ca --server letsencrypt

# 先腾出 80
systemctl stop nginx 2>/dev/null

~/.acme.sh/acme.sh --issue -d <YOUR_DOMAIN> --standalone --force

~/.acme.sh/acme.sh --install-cert -d <YOUR_DOMAIN> \
  --key-file       /etc/sing-box/cert/privkey.pem \
  --fullchain-file /etc/sing-box/cert/fullchain.pem \
  --reloadcmd      "systemctl restart sing-box"
```

**注意**：standalone 模式下 80 端口必须空闲，acme.sh 会记住 `Le_Webroot='no'`，续期时同样要 80 空闲。如果 80 上有 nginx，改用 `--webroot /var/www/acme` 并把 nginx 的 `/.well-known/acme-challenge/` 指过去。

---

## 6. 校验 + 启动

```bash
# 1) 语法与 schema 校验 —— 起不来先看这条的输出
sing-box check -c /etc/sing-box/config.json

# 2) 启动并设开机自启
systemctl enable --now sing-box
sleep 2

# 3) 看状态
systemctl is-active sing-box
systemctl status sing-box --no-pager -l | tail -20

# 4) 确认端口
ss -tlnp | grep ':443'
ss -ulnp | grep ':443'
```

`sing-box check` 通过但启动立刻退出的话，看 `journalctl -u sing-box -n 50 --no-pager`——90% 是证书路径错、端口被占、或字段名写错。

---

## 7. 服务端验证（这一步不能省）

### 7.1 REALITY 伪装是否成立

```bash
# 用正确 SNI 握手，应该拿到目标站的真实证书
openssl s_client -connect 127.0.0.1:443 -servername <REALITY_TARGET> -alpn h2 </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer
# 期望：subject 是目标站的（比如 CN = www.apple.com），issuer 是正经 CA
```

**判读要点**：未通过认证的客户端，REALITY 会把整条 TLS 连接**原样转发**给 target，所以证书是目标站**自己发出来的**，不是本地伪造的。这意味着：

- 正确 SNI 和错误 SNI 都会看到目标站的证书 —— 这正是伪装成功的样子，外人无法通过证书区分
- 真正的判别标准是**证书链完整可验证**：`openssl s_client ... -verify_hostname <REALITY_TARGET>` 应输出 `Verify return code: 0 (ok)`；用错误 hostname 校验则会报 `hostname mismatch`
- 如果 target 挂掉或不可达，你会看到握手失败/空响应 —— 那说明 target 选错了，换一个

```bash
# 更严格的验证：链完整 + 主机名匹配
echo | openssl s_client -connect 127.0.0.1:443 \
  -servername <REALITY_TARGET> -verify_hostname <REALITY_TARGET> 2>&1 \
  | grep -E 'Verify return code|subject='
# 期望：Verify return code: 0 (ok)
```

### 7.2 Hysteria2 证书

```bash
openssl s_client -connect 127.0.0.1:443 -servername <YOUR_DOMAIN> -alpn h3 </dev/null 2>/dev/null \
  | grep -E 'Verify return code|subject='
# 期望 Verify return code: 0 (ok)
```

### 7.3 端口真的在监听

```bash
ss -tlnp | grep ':443'     # 要有 sing-box
ss -ulnp | grep ':443'     # 用 Hysteria2 才需要
```

---

## 8. 端到端验证（最关键的一步）

**不要**先在自己电脑上折腾客户端——先证明服务器自己连得通自己。这能一刀切开"服务器问题"和"客户端/本地网络问题"。

在服务器上临时起一个 sing-box 客户端，用它自己的 443 做出口：

```bash
mkdir -p /root/e2e

cat > /root/e2e/client.json <<'EOF'
{
  "log": { "level": "warn" },
  "inbounds":[{ "type":"socks","tag":"in","listen":"127.0.0.1","listen_port":10801 }],
  "outbounds":[{
    "type":"vless","tag":"proxy","server":"127.0.0.1","server_port":443,
    "uuid":"<UUID>","flow":"xtls-rprx-vision",
    "tls":{"enabled":true,"server_name":"<REALITY_TARGET>",
           "utls":{"enabled":true,"fingerprint":"chrome"},
           "reality":{"enabled":true,"public_key":"<PUBLIC_KEY>","short_id":"<SHORT_ID>"}}
  }]
}
EOF

sing-box run -c /root/e2e/client.json &
sleep 2

curl -s --socks5-hostname 127.0.0.1:10801 https://api.ipify.org; echo
# 期望：输出本机公网 IP

curl -s -o /dev/null -w '%{http_code} %{time_total}s\n' \
  --socks5-hostname 127.0.0.1:10801 https://www.google.com/generate_204
# 期望：204 + 一个合理的耗时（<1s）

kill %1
```

Hysteria2 同理，把 outbound 换成：

```json
{ "type":"hysteria2","tag":"proxy","server":"127.0.0.1","server_port":443,
  "password":"<HY2_PASSWORD>",
  "tls":{"enabled":true,"server_name":"<YOUR_DOMAIN>","alpn":["h3"]} }
```

**这一步通了，才去配客户端**。不通就回第 11 节。

---

## 9. 生成客户端配置

### 9.1 分享链接（v2rayN / Shadowrocket / NekoBox 直接导入）

**VLESS REALITY**：
```
vless://<UUID>@<SERVER_IP>:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=<REALITY_TARGET>&fp=chrome&pbk=<PUBLIC_KEY>&sid=<SHORT_ID>&type=tcp#<备注名>
```

**Hysteria2**：
```
hysteria2://<HY2_PASSWORD>@<SERVER_IP>:443?sni=<YOUR_DOMAIN>&alpn=h3#<备注名>
```

字段对应别搞错：
- `pbk` = **PublicKey**（不是 PrivateKey）
- `sid` = short_id
- `fp` = 浏览器指纹，用 `chrome`；**必须支持 MLKEM**，只有 chrome / firefox / safari 有保证

### 9.2 Clash / Mihomo

```yaml
proxies:
  - name: "reality"
    type: vless
    server: <SERVER_IP>
    port: 443
    uuid: <UUID>
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: <REALITY_TARGET>
    client-fingerprint: chrome
    reality-opts:
      public-key: <PUBLIC_KEY>
      short-id: <SHORT_ID>

  - name: "hy2"
    type: hysteria2
    server: <SERVER_IP>
    port: 443
    password: <HY2_PASSWORD>
    sni: <YOUR_DOMAIN>
    alpn: [h3]
    up: "50 Mbps"      # 填真实值
    down: "200 Mbps"   # 填真实值

proxy-groups:
  - name: "PROXY"
    type: fallback          # 按顺序测，用第一个通的
    proxies: ["reality", "hy2"]
    url: "https://www.gstatic.com/generate_204"
    interval: 300
```

`type: fallback` 的语义是「按 `proxies` 顺序探测，用第一个可用的」。想要手动切换就用 `type: select`。

### 9.3 端口跳跃（Hysteria2 可选）

运营商对单一 UDP 端口限速时，可以让客户端在一段端口间跳。服务端加 iptables 把整段转到 443：

```bash
for p in $(seq 20000 20100); do
  iptables -t nat -A PREROUTING -p udp --dport $p -j REDIRECT --to-ports 443
done
# 持久化
apt install -y iptables-persistent && netfilter-persistent save
```

客户端填 `server: <IP>:20000-20100`。

---

## 10. 交付前自检清单

- [ ] `sing-box check` 通过
- [ ] `systemctl is-active sing-box` = active，且 `systemctl is-enabled` = enabled
- [ ] `ss` 能看到 443 的监听
- [ ] 正确 SNI 能拿到目标站真实证书，`-verify_hostname` 返回 `code: 0 (ok)`
- [ ] 第 8 节端到端测试：出口 IP 正确、`generate_204` 返回 204
- [ ] 云厂商安全组放行了 443（TCP + 需要的 UDP）
- [ ] 防火墙放行了 443
- [ ] 时间同步 = yes
- [ ] 客户端用**真实**带宽值填上/下行
- [ ] 旧配置已备份到 `/root/proxy-backup/<时间戳>/`
- [ ] 记录下所有凭据（UUID / 密钥对 / short_id / 密码），别只留在服务器上

---

## 11. 失败排查

### 11.1 先做三件事，别猜

```bash
# ① 服务活着吗
systemctl status sing-box --no-pager -l | head -20

# ② 端口在吗
ss -tlnp | grep 443; ss -ulnp | grep 443

# ③ 日志说了什么
journalctl -u sing-box -n 80 --no-pager
```

### 11.2 对照表

| 现象 | 原因 | 处理 |
|---|---|---|
| 服务起不来，日志 `unknown field` | sing-box 1.14 有破坏性改名 | 见 11.3 |
| 服务起不来，`address already in use` | 443 被 nginx 等占用 | 见 2.5 |
| 客户端连上但**完全没流量** | `flow` 不一致 / `pbk` 填成私钥 | 核对第 4 节，pbk 用 PublicKey |
| REALITY 报 `invalid connection` | target 不支持 TLS1.3 或 h2；short_id 长度错；时间不同步 | 逐个排：`openssl` 验目标、short_id 必须是偶数长度 hex、`timedatectl` 看同步 |
| 握手成功但速度极慢 | 线路问题或目标站选得远 | 先换 target 试；不行就是线路，换机 |
| Hysteria2 连不上 | 运营商掐 UDP / 安全组没放 UDP / 证书路径错 | `ss -ulnp` 看监听、控制台放 UDP、验证书 |
| Hysteria2 能连但更卡 | `bandwidth` 填虚高了 | 改成真实带宽的 80% 左右 |
| 国内能 ping 通、代理完全不通 | 大概率被墙 | 从境外机器测 443 是否可达；不可达就换 IP |
| 客户端一切正常但**打不开网页** | DNS 或分流问题 | 先在客户端测 `curl -x socks5h://127.0.0.1:端口 https://api.ipify.org` |

### 11.3 sing-box 1.14 常见破坏性改名（老配置照抄会起不来）

| 旧写法 | 新写法 | 从哪个版本 |
|---|---|---|
| TUN `inet4_address` | `address` | 1.12 移除 |
| inbound `sniff: true` | route 里 `{"action":"sniff"}` | 1.13 |
| outbound `type: "dns"` | route 里 `{"action":"hijack-dns"}` | 1.13 |
| outbound `type: "block"` | route 里 `{"action":"reject"}` | 1.13 |
| DNS server `address` / `address_resolver` | `server` / `domain_resolver` | 1.14 |
| `dns.independent_cache` | **删除该字段**（1.14 缓存恒按 transport 建键） | 1.14 |
| `route.rule_set[].download_detour` | `http_client` + 顶层 `http_clients` | 1.14 弃用，1.16 移除 |

### 11.4 REALITY 字段名对照（Xray 与 sing-box 不同）

| 含义 | Xray | sing-box |
|---|---|---|
| 伪装目标 | `dest`（新名 `target`） | `handshake.server` |
| 私钥 | `privateKey` | `private_key` |
| 公钥 | `publicKey` | `public_key`（客户端） |
| 传输层 | `network: "tcp"` 即 RAW | 默认就是 |

**REALITY 只支持 RAW / XHTTP / gRPC**。WS、HTTPUpgrade、mKCP 开了会直接报 `REALITY only supports RAW, XHTTP and gRPC for now.`

### 11.5 判断是不是被墙

```bash
# 从国内 ping（会通，因为 ICMP 通常不墙）
ping -c 3 <SERVER_IP>
# 从境外机器（比如另一台 VPS）测 443
curl -sv --max-time 8 https://<SERVER_IP>:443 2>&1 | head -20
```

国内通、境外也不通 → IP 被墙了。国内通、境外通、客户端不通 → 客户端配置问题。

---

## 12. 一句话总结

> 装 sing-box → 开 443 → 写 REALITY 配置（target 选对）→ `sing-box check` → 起服务 → **在服务器上用客户端连自己验通** → 再配客户端。

**最容易踩的三个坑**：443 端口被占、REALITY target 选错、客户端 `pbk` 填成私钥。
