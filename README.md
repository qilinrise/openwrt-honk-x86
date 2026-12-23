# OpenWrt x86_64 — honk 软路由固件

ImmortalWrt 25.12 分支 + honk（daeuniverse 官方 feed，含 doona 面板）+
luci-theme-maofan，GitHub Actions 云编译，每周自动构建，也可手动触发。

## 规格

- 目标：x86/64 generic，squashfs，UEFI + Legacy 双镜像
- 分区固定：内核 64MB / rootfs 2048MB（每次构建一致，无损升级的前提）
- 默认 LAN：`192.168.8.1`（仅全新安装；保留配置升级不覆盖）
- root 密码：构建时由 Actions secret `ROOT_PASSWORD_HASH` 注入哈希，仓库里没有明文
- 内核自带 BTF（honk CO-RE eBPF 必需），honk 从最新 release tag 源码构建

## 插件与优化（与 honk 协同，不重复接管）

- honk + luci-app-honk + doona，geo 数据随包
- 全锥形 NAT（IPv4/IPv6，kmod-nft-fullcone）+ UPnP/NAT-PMP
- BBR + fq、irqbalance、Packet Steering、conntrack/缓冲区调优
- SQM/cake（默认关，按带宽在 LuCI 里开）、Watchcat、DDNS、nlbwmon、
  ttyd、WireGuard、iperf3、常见 x86/USB 网卡驱动
- 故意不开：流量卸载（会绕过 honk eBPF 捕获）、TurboACC、
  AdGuard/SmartDNS 类（与 honk 的 DNS 重复接管）
- 双栈保留，WAN IPv6 不动

## 刷机与无损升级

- 全新安装：把 `*combined*.img.gz`（UEFI 用 `*combined-efi*.img.gz`）写盘
- 无损升级：LuCI「系统 → 备份/升级」上传同款 combined 镜像，
  **勾选保留配置**。honk 配置/订阅（`/etc/honk`）、全部 UCI 配置、
  root 密码都会保留；插件都烘焙在固件里，升级不丢。
- 回滚：刷回上一个 Release 的镜像，同样保留配置。

## 首次使用

1. 浏览器打开 `192.168.8.1` 登录 LuCI（maofan 主题）。
2. 「服务 → honk」里启用服务前，先到 doona 面板
   （`http://192.168.8.1:9527/`）建管理员账号、加订阅和分流规则。
   honk 默认不自启，配置好再打开开机自启。
3. WAN 若是 PPPoE，在「网络 → 接口」里改 wan 协议填账号。

注意：不要用 apk 安装内核模块（自编内核 ABI 与官方源不一致）；
用户态软件包可以装，honk 也可从 daeuniverse 源单独升级。
