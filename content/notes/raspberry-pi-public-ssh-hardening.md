---
title: "把树莓派安全地暴露到公网：端口转发、DDNS 与 SSH 加固实录"
linkTitle: "树莓派公网 SSH 加固"
date: 2026-11-30T19:30:00+08:00
description: "出差访问家里树莓派的完整链路：确认公网 IP、双层端口转发、DDNS 域名解析，以及一套 SSH 安全加固清单（密钥登录、ufw、fail2ban、自动更新），附 Debian 13 上的踩坑记录。"
layout: note
draft: false
url: "/notes/raspberry-pi-public-ssh-hardening/"
---

> 验证环境：树莓派 5 · Debian 13 (trixie) · OpenSSH `10.0p2` · ddns-go（最新版）
> 网络环境：电信宽带（公网 IPv4 + IPv6）· 光猫路由模式 · 自有路由器二级路由
> 适用场景：人在外面（酒店 / 手机热点）随时 SSH 回家里的树莓派，且不希望它变成公网上的肉鸡。
> 最后更新：2026-11-30

---

## 1. 目标与链路

出差时想 SSH 回家里树莓派，难点是家庭宽带通常在运营商 NAT 后面，公网"找不到"你。这次的实际链路是：

```text
手机流量/酒店WiFi
      │  ssh -p 36022 your-user@你的域名
      ▼
公网 IPv4（致电 10000 确认）
      │  光猫：36022 → 192.168.1.99（路由器 WAN 侧）
      ▼
路由器（LAN 网段 192.168.2.0/24）
      │  36022 → 192.168.2.123（树莓派）
      ▼
树莓派 sshd（监听 36022）
```

把 `your-user`、内网 IP 和域名换成你自己的。两层设备各做一次端口转发：光猫把 36022 转给路由器，路由器再转给树莓派。本文端口一律用 36022 作示例，换成你的端口号即可。

## 2. 第一步：确认到底有没有公网 IP

这是整个方案的地基，别猜，去确认：

- **打运营商客服电话**（电信 10000）报宽带账号，直接问"是否公网 IP"。客服确认后当天就生效，比网页自查靠谱。
- **IPv4 自查**：光猫 WAN 口显示的 IPv4 与 `curl ip.sb` 返回值一致，就是真公网；如果 WAN 口是 `100.64.x.x` 开头，那是运营商级 NAT（CGNAT），需要申请公网或改走内网穿透。
- **IPv6 自查**：光猫 WAN 口 IPv6 若是 `240e::/20` 开头（电信的全球单播段），就是公网 IPv6；`fe80::` 是链路本地、`fd00::/8` 是私有地址，都不算数。

> 家里有 IPv6 的话，后续可以把它作为备用通道（配 DDNS 解析 AAAA 记录），出差手机热点基本都带 IPv6。

## 3. 第二步：双层端口转发

1. **光猫管理页**（一般是 `192.168.1.1`）：端口转发，协议 TCP，外部端口 36022，内部地址填**路由器的 WAN IP**（示例 `192.168.1.2`）。
2. **路由器管理页**：端口转发，TCP 36022 → 树莓派内网 IP（示例 `192.168.2.123`）。
3. 树莓派上先起个测试服务验证链路：`python3 -m http.server 8080`，手机**关 WiFi 用流量**访问 `http://公网IP:36022`（这里是举例，SSH 转发对应的服务是 sshd，先用 HTTP 服务验证转发链路更直观）。

两个坑：

- **NAT 回环（hairpin）**：在内网里访问自己的公网 IP 或域名，多数家用光猫不支持，会超时。所以局域网内测试一律用内网 IP，公网连通性交给手机流量测。
- **UDP 转发**：SSH 只用 TCP。转发配置里的 UDP 部分对 SSH 无用，留着无害，以后要上 WireGuard 时再利用。

## 4. 第三步：DDNS

公网 IPv4 是动态的，隔几天就变，需要 DDNS 追着更新解析记录：

- 工具用 [ddns-go](https://github.com/jeessy2/ddns-go)（单二进制、Web 配置、支持阿里/腾讯/百度/Cloudflare 等），树莓派上 `sudo ./ddns-go -s install` 装成服务。
- IPv4/IPv6 获取方式选"**网卡获取**"——直接读本机网卡上的地址，比查公网接口准。
- DNS 服务商的 AccessKey **最小权限**：只授 DNS 权限，别用主账号 AK。
- Web 管理页（默认 9876）保持"禁止公网访问"，并**设置登录用户名密码**——同网段还有 IoT 设备，裸奔的管理页等于把 DNS 配置权交出去。

## 5. 第四步：SSH 加固清单（核心）

端口转发一旦生效，sshd 就暴露在公网上，扫描器几分钟内就会摸到门。按顺序做这一套：

**0) 先部署公钥，再动配置**——这是铁律：

```bash
# 在你常用的电脑上执行，确认免密登录成功后再继续
ssh-copy-id -p 36022 your-user@你的域名
```

**1) sshd 配置**：写到 `/etc/ssh/sshd_config.d/99-hardening.conf`（Debian 系的 sshd_config.d 会被主配置 include）：

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
AllowUsers your-user
X11Forwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
```

重启前必须校验，改错了会连不上：

```bash
sshd -t && sudo systemctl restart sshd
```

**保持当前会话不断开，另开一个终端验证能登录，再关旧会话**——这是防止把自己锁死的唯一稳妥做法。

**2) 主机防火墙 ufw**：公网只放 SSH 端口，管理界面只放局域网：

```bash
sudo apt install ufw
sudo ufw allow 36022/tcp comment 'SSH public'
sudo ufw allow from 192.168.2.0/24 to any port 9876 comment 'ddns-go web LAN'
sudo ufw --force enable
```

**3) fail2ban 防爆破**：

```bash
sudo apt install fail2ban
sudo tee /etc/fail2ban/jail.d/sshd.local <<'EOF'
[sshd]
enabled  = true
port     = 36022
backend  = systemd
maxretry = 3
findtime = 10m
bantime  = 1h
bantime.increment = true
bantime.maxtime = 1w
EOF
sudo systemctl enable --now fail2ban
```

**4) 自动安全更新 + 清理多余服务**：

```bash
sudo apt install unattended-upgrades
sudo systemctl disable --now rpcbind rpcbind.socket   # 111 端口没必要开着
```

**5) 改掉弱口令**：路由器管理密码、光猫超级管理员密码、以及所有用户密码。SSH 链路再硬，管理后台弱口令一破全白搭。

## 6. 验证清单

- [ ] 手机流量下 `ssh -p 36022 your-user@你的域名` 正常登录
- [ ] 密码登录被拒：`ssh -o PreferredAuthentications=password` 返回 `Permission denied (publickey)`
- [ ] `ufw status` 只暴露 SSH 端口，9876 仅限局域网网段
- [ ] `fail2ban-client status sshd` 正常，journal 匹配到 sshd 单元
- [ ] `ss -tln` 里没有多余的监听（111 之类已关）
- [ ] 故意输错密码 3 次，IP 被封禁（测完自己解封或等 1 小时）

## 7. 踩过的坑

1. **Debian 13 上 fail2ban 不工作**：trixie 默认不装 rsyslog，sshd 日志只在 journald 里，jail 必须写 `backend = systemd`，否则 filter 永远匹配不到，静静失效。
2. **NAT 回环不通**：内网访问自己的域名超时是正常现象，别在这上面浪费排查时间，公网连通性用手机流量验证。
3. **改 sshd 前先 `ssh-copy-id`**：关密码登录之前确认公钥能登录，否则就是一次真实的"把自己锁在门外"。
4. **`sshd_config.d` 的加载顺序**：数字前缀越小越先读，后面的同名指令覆盖前面的；自定义加固放 `99-hardening.conf` 基本稳。
5. **IoT 设备同网段**：家里 ESP32 之类设备不可信，主机防火墙把管理端口限定到具体网段，别图方便全网放行。
6. **远程代操作要有"读屏"能力**：如果像我一样用脚本/工具远程执行加固，务必选支持交互式注入与屏幕回读的方式，sudo 密码提示、apt 进度都能盯到，出错当场回滚。

## 8. 进阶方向

- **WireGuard 替代 SSH 暴露**：把转发协议从 TCP 换成 UDP、目标换成 wg，公网扫描器只会看到一个不响应握手的 WireGuard 端点，SSH 彻底不出隧道。
- **Tailscale 做备用通道**：免费、零配置、NAT 打洞，与端口转发方案共存——主路（DDNS+端口转发）挂了走备路。
- **IPv6 直连**：给 AAAA 记录配 DDNS，手机热点下 IPv6 直连速度通常比中继好。

---

出差前的最后检查就三条：`ping` 一下域名确认在线、手机流量试一次 SSH、看一眼 `fail2ban-client status sshd`。做到这套，树莓派就能安心 7×24 跑着等你了。
