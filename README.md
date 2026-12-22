# EdgeSignal Remote v12.0

> **全平台一体化、100% 可私有化部署的新一代远程控制与远程桌面平台**  
> **All-in-One, 100% Self-Hosted Cross-Platform Remote Control & Remote Desktop Suite**

[![Version](https://img.shields.io/badge/version-v12.0-blue.svg)](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Kylin%20%7C%20Android%20%7C%20iOS%20%7C%20Web-brightgreen.svg)](#全平台下载-v120)
[![Trial](https://img.shields.io/badge/trial-90%20Days%20Free-orange.svg)](#试用与商业授权)
[![License](https://img.shields.io/badge/license-Commercial%20%2F%20Free%20Trial-lightgrey.svg)](./LICENSE)

**EdgeSignal Remote** 面向个人、企业 IT 运维、工业控制与政企信创团队打造。所有安装包**开箱即享 90 天全功能免费试用**，支持局域网免中转直连、公网 WebRTC P2P 打洞以及 100% 私有化中转服务器部署，账号与画面数据完全自主可控，不经过任何第三方公有云。

---

## 核心特性

- **控制端与被控端合二为一**：下载安装一个客户端即可随时发起远程控制，也可一键开启/关闭本机被控服务，保护隐私。
- **100% 私有化部署，数据不出企业**：提供独立单文件中转服务端 `edgesignal-relay`（支持 Linux / 银河麒麟 / Windows Server 及 Docker），内置 Web 门户、管理后台 `/admin` 与 STUN 打洞服务。
- **局域网直连 + P2P 打洞 + 私有中转自动切换**：
  - 同局域网通过 `IP:5588` 或扫码秒级直连，零公网依赖；
  - 跨网连接优先尝试 WebRTC P2P UDP 打洞直连，链路异常毫秒级无感回落私有中转隧道。
- **超低延迟与生产力工具集**：DXGI GPU 硬件级截屏（Win7 自动降级 GDI）、OpenH264 编码 + WebCodecs 硬件解码、多显示器切换、双向剪贴板、大文件流式传输、仅观看防误触模式（Read-Only）与系统快捷指令。
- **全平台原生兼容（含国产信创）**：覆盖 Windows (Win7 SP1~Win11 x64/x86)、银河麒麟 Kylin V10 / 统信 UOS / Linux (x86_64 & ARM64 飞腾/鲲鹏)、macOS (Apple Silicon & Intel)、Android（控制+被控一体）、iOS 及现代浏览器 Web 端。
- **企业安全治理**：PBKDF2-SHA256 账号鉴权、离职员工毫秒级强制踢断、集群接入密钥隔离、自定义品牌 Logo。

---

## 全平台下载 (v12.0)

> 前往 [**Releases 发行版页面**](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest) 查看全部文件，或点击下方表格直接下载：

### 1. 客户端下载（控制端 + 被控端一体化）

| 平台 | 适用系统 / 架构 | 安装包下载（直链） | 大小 | 说明 |
| :--- | :--- | :--- | :---: | :--- |
| **Windows (64位)** | Win7 SP1 ~ Win11 (x64) | [EdgeSignal-Remote-Setup-Win-x64.exe](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-Setup-Win-x64.exe) | 81.6 MB | 推荐：图形化安装向导 |
| **Windows (64位便携)** | Win7 SP1 ~ Win11 (x64) | [EdgeSignal-Remote-Portable-Win-x64.exe](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-Portable-Win-x64.exe) | 85.4 MB | 免安装绿色单文件版 |
| **Windows (32位)** | Win7 SP1 ~ Win10 (x86) | [EdgeSignal-Remote-Setup-Win-x86.exe](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-Setup-Win-x86.exe) | 75.8 MB | 32位老旧设备/工控机安装版 |
| **Windows (32位便携)** | Win7 SP1 ~ Win10 (x86) | [EdgeSignal-Remote-Portable-Win-x86.exe](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-Portable-Win-x86.exe) | 80.0 MB | 32位免安装单文件版 |
| **macOS (M1~M4)** | macOS 12+ Apple Silicon | [EdgeSignal-Remote-macOS-arm64.zip](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-macOS-arm64.zip) | 37.7 MB | 解压拖入 `/Applications` |
| **macOS (Intel)** | macOS 12+ Intel x64 | [EdgeSignal-Remote-macOS-x64.zip](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-macOS-x64.zip) | 39.4 MB | 解压拖入 `/Applications` |
| **Linux / 银河麒麟** | Ubuntu / Debian / UOS / Kylin (x86_64) | [edgesignal-remote_12.0.0_amd64.deb](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/edgesignal-remote_12.0.0_amd64.deb) | 39.5 MB | `.deb` 安装包 |
| **Linux / 银河麒麟** | 飞腾 / 鲲鹏 / ARM64 (Kylin V10) | [edgesignal-remote_12.0.0_arm64.deb](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/edgesignal-remote_12.0.0_arm64.deb) | 38.0 MB | ARM64 `.deb` 安装包 |
| **Linux 通用包** | 任意 Linux 发行版 (x86_64 / ARM64) | [linux-x64.tar.gz](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/edgesignal-remote-12.0.0-linux-x64.tar.gz) / [linux-arm64.tar.gz](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/edgesignal-remote-12.0.0-linux-arm64.tar.gz) | ~39 MB | 解压运行 `./install.sh` |
| **Android** | Android 7.0+ (控制+被控) | [EdgeSignal-Remote-Android.apk](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-Android.apk) | 0.1 MB | 支持手机控电脑 & 电脑控手机 |
| **iOS (iPhone/iPad)** | iOS 14+ / iPadOS | [EdgeSignal-Remote-iOS.mobileconfig](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-iOS.mobileconfig) / [XcodeSource.zip](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-iOS-XcodeSource.zip) | 0.1 MB | 免签 WebClip 描述文件 + 自签脚本/工程 |

### 2. 私有化中转服务端下载（可选，跨公网连接时部署）

| 服务器平台 | 适用架构 | 部署包下载（直链） | 大小 |
| :--- | :--- | :--- | :---: |
| **Linux / 银河麒麟 (x64)** | Ubuntu / CentOS / Kylin x86_64 | [edgesignal-relay-linux-x64.tar.gz](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/edgesignal-relay-linux-x64.tar.gz) | 39.5 MB |
| **Linux / 银河麒麟 (ARM64)** | 飞腾 / 鲲鹏 / ARM64 | [edgesignal-relay-linux-arm64.tar.gz](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/edgesignal-relay-linux-arm64.tar.gz) | 38.0 MB |
| **Windows Server (x64)** | Windows Server 2016/2019/2022 | [edgesignal-relay-win-x64.zip](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/edgesignal-relay-win-x64.zip) | 40.1 MB |

### 3. 完整性校验与代码签名公钥

- [SHA256SUMS.txt](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/SHA256SUMS.txt)（全量安装包 SHA-256 哈希清单）
- [SHA256SUMS.txt.p7s](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/SHA256SUMS.txt.p7s)（PKCS#7 数字签名文件）
- [W_LEI-CodeSign-Public.cer](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/releases/latest/download/W_LEI-CodeSign-Public.cer)（官方公开代码签名公钥证书）

验签与安全说明详见 [SECURITY.md](./SECURITY.md)。

---

## 快速上手

### 场景 1：局域网直连（无需部署服务器，10 秒即用）
1. 两台电脑均下载安装 Windows / macOS / Linux 客户端；
2. 被控电脑打开 **EdgeSignal Remote → This PC (Host)**，开启被控开关并记下本机局域网 IP（默认端口 `5588`）与访问密码；
3. 控制端输入 `IP:5588`（或手机扫描界面二维码）即可秒级直连。

### 场景 2：1 分钟部署企业私有化中转服务器（Linux / 银河麒麟）
```bash
mkdir -p ~/edgesignal-setup && cd ~/edgesignal-setup
tar -xzf edgesignal-relay-linux-x64.tar.gz
chmod +x edgesignal-relay install_relay.sh

sudo RELAY_PORT=8080 \
     RELAY_STUN_PORT=3478 \
     RELAY_CLUSTER_KEY="YOUR-SECRET-CLUSTER-KEY" \
     RELAY_ADMIN_USER="admin" \
     RELAY_ADMIN_PASSWORD="YourStrongPassword@2026" \
     ./install_relay.sh ./edgesignal-relay
```
> 完整 Docker Compose 部署、Nginx HTTPS/WSS 配置、全端对接与故障排查请阅读：
> - [📘 01 - EdgeSignal Remote 产品功能说明书](./docs/01-EdgeSignal-Remote-产品功能说明书.md)
> - [📗 02 - EdgeSignal Remote 私有化部署与运维指南](./docs/02-EdgeSignal-Remote-私有化部署与运维指南.md)

---

## 试用与商业授权

- **免费全功能试用 90 天**：下载安装或私有部署后自动开启 **90 天完整功能试用**，无需预申请授权码，无功能阉割。
- **90 天后商业授权**：采用 ECDSA P-256 非对称硬件绑定离线授权，支持按年（1年/2年/3年）、自定义时长或**永久买断**，一机一码、离线激活、数据完整保留。
- **企业定制与服务**：支持企业私有化部署协助、内网适配、OEM 品牌定制及大客户批量授权。

### 授权购买 / 技术支持 / 商务合作
- 联系邮箱：`247767189@qq.com` / `dfmcwlcn@gmail.com`
- 问题反馈与功能建议：欢迎直接在本仓库提交 [**Issues**](https://github.com/dfmcwlcn-star/EdgeSignal-Remote/issues)

> 如果这个工具帮到了你，欢迎点击右上角 **Star ⭐** 支持作者持续迭代维护！
