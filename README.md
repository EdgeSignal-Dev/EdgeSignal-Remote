# EdgeSignal Remote v12.0

> **面向企业运维、工业控制与政企信创的 100% 私有化远程控制平台**  
> **100% Self-Hosted All-in-One Remote Desktop for IT Ops, Industrial Control & Enterprise Intranet**

[![Version](https://img.shields.io/badge/version-v12.0-blue.svg)](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Web%20%7C%20Kylin%20V10%20%7C%20Linux%20%7C%20macOS%20%7C%20Android%20%7C%20iOS-brightgreen.svg)](#全平台下载-v120)
[![Trial](https://img.shields.io/badge/trial-90%20Days%20Full%20Free-orange.svg)](#试用政策与商业定价)
[![License](https://img.shields.io/badge/license-Commercial%20%2F%2090--Day%20Trial-lightgrey.svg)](./LICENSE)

**EdgeSignal Remote** 专为**中小企业 IT 运维、工厂车间/工控机维护、政企信创内网与软件/设备厂商售后支持**打造。  
支持**纯内网零公网直连**、**WebRTC P2P 打洞**与**私有化中转部署**，无需经过任何第三方公有云，**告别限速、广告弹窗、强制升级与按设备数按年高额付费**。所有安装包**开箱即享 90 天全功能免费试用（不限功能、不限设备数、无需注册）**。

---

## 为什么选择 EdgeSignal Remote？

针对实际运维与工控场景中最头疼的问题，做了以下针对性设计：

| 常见痛点 | EdgeSignal Remote 解决方案 |
| :--- | :--- |
| **甲方/临时电脑不让装软件** | 私有中转自带**免安装 Web 远控门户**，浏览器打开即可远控（支持明文 HTTP 内网 H.264 硬件解码、直接 `Ctrl+C/V` 剪贴板、拖拽传无限大文件） |
| **工厂车间大量 Win7 32/64位老旧工控机** | 原生兼容 **Win7 SP1 ~ Win11（x64/x86）**，自动切换零分配 GDI 64×64 差分采集，内嵌零依赖 OpenH264，免安装绿色单文件即可稳跑 |
| **公有云远控限速、弹广告、断外网不能用** | 100% 私有化部署在自有服务器或纯内网，支持**局域网直连 + WebRTC P2P 打洞 + 私有中转自动切换**，不限速、无广告、数据不出内网 |
| **工控/生产主机巡检怕误触出事故** | 内置**「仅观看防误触模式（Read-Only）」**，服务端锁死键鼠输入并释放按键，安全巡检演示零风险 |
| **员工离职后仍有远控权限、泄露服务器地址** | 管理员停用/删除账号后**毫秒级作废 Token 并强断全部正在进行的远控画面**；支持 **Admin PIN 锁 + AES-256-GCM 加密 `deploy-policy.json`** 静默下发，员工完全看不到、改不了企业中转地址 |
| **国产信创环境与企业 OEM 贴牌需求** | 原生提供 **银河麒麟 Kylin V10 / 统信 UOS（x86_64 & 飞腾/鲲鹏 ARM64）** 独立包；支持后台自定义企业品牌 Logo，并承接完整 **OEM 贴牌定制** |

---

## 核心功能详解

### 1. 超低延迟音视频与三层自适应解码引擎（Windows + Web 主力旗舰）
- **Windows 双采集引擎 + 零空闲功耗**：
  - **Win8 / Win10 / Win11**：采用 **DXGI Desktop Duplication GPU 硬件级脏矩形与移动矩形采集**，仅拷贝变化区域；纯鼠标移动不触发重编码；
  - **Win7 SP1 / 锁屏 / UAC / 虚拟显卡**：自动无缝回退零分配 **GDI 64×64 块级差分扫描引擎**；无连接或静止画面时 **0 CPU / 0 带宽占用**。
- **内置零依赖 OpenH264 v2.5.0 实时编码 + JPEG / WebP 并行脏块编码**：
  - 内嵌 Cisco **OpenH264**（x64/x86 原生自带，Win7 开箱即用），0 B 帧屏幕文字清晰度优化模式；
  - **智能码率与分辨率自适应**：中转通道自动控流省服务器带宽（最高 `1920×1200` / `3.5 Mbps`），局域网与 P2P 直连自动释放高画质（最高 `2560×1440` / `16 Mbps`）；
  - **6 档一键画质预设 + 精细滑块**：内置 `H.264 流畅推荐` / `H.264 超清` / `H.264 低带宽` / `JPEG 清晰办公` / `JPEG 60FPS 高刷` / `WebP 压缩脏块`，并支持 `10~60 FPS`、画质、`50%~100%` 缩放实时热调。
- **浏览器三层自适应 H.264 解码 + 滑动窗口背压流控**：
  - **L1 硬件直解**：优先使用浏览器 **WebCodecs `VideoDecoder`** 硬件加速直出 Canvas；
  - **L2 纯 JS fMP4 + MSE 硬解**：内置 Annex-B 转 fMP4 封装器，即便在**明文 HTTP 纯内网环境**也能启用 GPU 硬解并自动追帧；
  - **L3 自动降级 JPEG 脏块**：老旧浏览器永不黑屏；配合滑动窗口 ACK 背压机制，弱网不堆积延迟。

### 2. 三重网络通道：局域网直连 · WebRTC P2P 热切 · 多节点私有中转
- **局域网零配置直连**：无需搭建服务器，输入 `IP:5588` 或用手机扫描软件内置的**多网卡局域网二维码**即可秒连；端口占用自动顺延探测。
- **WebRTC P2P UDP 打洞无感热切（3 独立数据通道）**：
  - 私有中转建链后后台静默打洞（不拖慢首帧秒开），中转服务端内置 **RFC 5389 双栈 IPv4/IPv6 STUN 服务**（UDP `3478`）；
  - 独立拆分 **`video`**（有序视频流，超 32KB 自动分片重组）、**`mouse`**（无序零队头阻塞，指针丝滑跟手）、**`ctrl`**（可靠点击、键盘、剪贴板与 ACK）3 条 DataChannel；
  - 打洞成功即切入 P2P 直连（**中转流量归零 + 自动提速至高码率**），断链毫秒级回退私有中转并补发关键帧。
- **多节点高可用私有中转 + 双栈智能去重**：
  - 支持配置多个中转地址，并发探测延迟并自动合并同一物理机的 **IPv4 / IPv6 双栈与域名别名**，按最低 RTT 择优与容灾切换；自动绕过本机系统代理（如 Clash / 公司代理）；
  - **二进制 WebSocket 反向多路复用隧道**：单条出站 WebSocket 承载全部 HTTP/WS 远控与大文件流，被控电脑**无需开放任何入站防火墙端口**。

### 3. 一体化桌面工作台与全能远程运维工具箱
- **控被控合二为一（免 UAC 提权 · 免预装 .NET）**：单程序同时发起远控与接受被控，一键启停被控与强断全部来访会话；内置**在线设备列表、★ 收藏夹、最近连接、自定义备注别名与记忆密码**；系统托盘后台常驻 + 开机静默自启；内嵌 **WebView2 独立远控视窗**（F11 全屏，Win7 缺少运行时自动回退默认浏览器）。
- **悬浮胶囊工具栏（支持自动隐藏）& 实时性能 HUD**：实时显示采集/解码引擎、通道类型（`⚡P2P` / `Relay` / `LAN`）、RTT 延迟、解码耗时、FPS、实时带宽与分辨率；支持**多显示器无缝切屏**、**Fit / 1:1 缩放**、**仅观看防误触模式（Read-Only）**、**一键无损 PNG 截图**及**局域网主机管理器 (`/manage`)**（分组、批量 Ping 测延迟、JSON 导入导出）。
- **丝滑键鼠、13 种光标同步 & 双向透明剪贴板**：支持 5 键鼠标（含侧键 X1/X2）、垂直/水平滚轮、50ms 真实光标形状同步、自动防卡键、中文/Unicode 直接注入，以及明文 HTTP 下也可用的双向剪贴板无感复制粘贴。
- **无限体积远程文件管理器**：快捷访问桌面/文档/下载及全部磁盘分区，支持搜索、新建文件夹、删除、断点续传流式下载与**全局拖拽文件到远程画面直接上传**（实时进度条 + `MB/s` 网速，无 30MB 体积限制）。
- **快捷系统指令、主机性能监控 & 远程电源控制**：一键 `Win+D` / `Ctrl+Shift+Esc` / `Alt+Tab` / `Win+E` / `Win+R` / `Win+L` / 释放卡键；每 2.5 秒实时监控远程主机 **CPU、内存、各磁盘占用、运行时长与活跃连接数**；支持二次确认**远程重启 / 关机**。
- **屏幕虚拟键盘 & 移动端触控双模式**：完整 6 行 QWERTY 虚拟键盘（支持粘滞组合键 + 中文发送栏）；手机/平板自动启用底部快捷栏，支持**直接触控（Tap Mode）**与**虚拟触控板（Trackpad 1.45× 加速 + 虚拟光标 + 双指右键/滚轮）**切换。

### 4. 企业级安全治理与零暴露批量部署
- **单文件私有化中转服务端 (`edgesignal-relay`)**：支持 Linux / 银河麒麟（`x64` / `ARM64` 一键 `systemd` 脚本与 Docker Compose）及 Windows Server，内嵌 Web 门户 (`/`) 与管理后台 (`/admin`)，支持白标自定义企业名称、副标题与品牌 Logo。
- **团队 RBAC 权限 & 离职员工毫秒级踢断**：PBKDF2-SHA256 10 万次加盐哈希存储；管理员在客户端 `Team & Users` 页或 `/admin` 后台停用/重置密码/删除员工账号时，**瞬间作废全部 Token 与会话并强断所有正在进行的 WebSocket 远控连接**。
- **防暴力破解 & 管理员 PIN 锁 / 加密部署策略 (`deploy-policy.json`)**：单 IP 连续 5 次输错设备密码锁定 3 分钟；管理员可设 PIN 锁隐藏并用 **AES-256-GCM 加密**中转地址与集群密钥，一键导出 `deploy-policy.json` 随安装包静默统一下发到全公司电脑，员工无法查看或篡改配置。

---

## 全端支持情况（如实说明）

| 平台 | 支持系统与架构 | 控制端 | 被控端 | 能力说明 |
| :--- | :--- | :---: | :---: | :--- |
| **Windows（主力旗舰）** | Win7 SP1 ~ Win11 (`x64` / `x86`) | ✅ | ✅ | 最完整体验：DXGI/GDI 双引擎、OpenH264、WebRTC P2P、WebView2 视窗、双向文件与剪贴板、系统托盘与开机自启 |
| **Web 浏览器（主力旗舰）** | Chrome / Edge / Firefox / Safari | ✅ | — | 免安装，打开私有门户 `/` 或直连 `IP:5588` 即可使用完整远程运维工具箱（含明文 HTTP 硬解） |
| **银河麒麟 / Linux（信创适配）** | Kylin V10 / UOS / Ubuntu / Debian / CentOS (`x86_64` & `ARM64` 飞腾/鲲鹏) | ✅ | ✅ | 单文件零 .NET 依赖，支持 `--headless`；X11 下搭配 `ffmpeg` + `xdotool` 支持完整控制与被控（Wayland 支持 `grim` 画面观看） |
| **macOS（配套支持）** | macOS 12+ (`Apple Silicon M1~M4` & `Intel x64`) | ✅ | ✅ | 一体化 `.app` 应用包，内置完整 5 标签控制台；被控采用 `screencapture` + CoreGraphics 鼠标与系统事件按键 |
| **Android（配套支持）** | Android 7.0+ (`APK`) | ✅ | ✅ | 控制端支持多中转聚合、收藏备注与文件传输；被控端支持 `MediaProjection` 录屏 + 无障碍点击/返回/主页/多任务（`:5589` 轻量直连） |
| **iOS（配套支持）** | iOS 14+ / iPadOS | ✅ | — | 免越狱免签 `.mobileconfig` 桌面全屏运行，另附原生 **SwiftUI + WKWebView Xcode 源码工程** |

---

## 全平台下载 (v12.0)

> 前往 [**Releases 发行版页面**](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest) 查看全部文件，或点击下方表格直接下载：

### 1. 客户端下载（控制端 + 被控端一体化）

| 平台 | 适用系统 / 架构 | 安装包下载（直链） | 大小 | 说明 |
| :--- | :--- | :--- | :---: | :--- |
| **Windows (64位)** | Win7 SP1 ~ Win11 (x64) | [EdgeSignal-Remote-Setup-Win-x64.exe](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-Setup-Win-x64.exe) | 81.6 MB | 推荐：图形化安装向导 |
| **Windows (64位便携)** | Win7 SP1 ~ Win11 (x64) | [EdgeSignal-Remote-Portable-Win-x64.exe](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-Portable-Win-x64.exe) | 85.4 MB | 免安装绿色单文件版 |
| **Windows (32位)** | Win7 SP1 ~ Win10 (x86) | [EdgeSignal-Remote-Setup-Win-x86.exe](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-Setup-Win-x86.exe) | 75.8 MB | 32位老旧设备/工控机安装版 |
| **Windows (32位便携)** | Win7 SP1 ~ Win10 (x86) | [EdgeSignal-Remote-Portable-Win-x86.exe](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-Portable-Win-x86.exe) | 80.0 MB | 32位免安装单文件版 |
| **macOS (M1~M4)** | macOS 12+ Apple Silicon | [EdgeSignal-Remote-macOS-arm64.zip](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-macOS-arm64.zip) | 37.7 MB | 解压拖入 `/Applications` |
| **macOS (Intel)** | macOS 12+ Intel x64 | [EdgeSignal-Remote-macOS-x64.zip](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-macOS-x64.zip) | 39.4 MB | 解压拖入 `/Applications` |
| **Linux / 银河麒麟** | Ubuntu / Debian / UOS / Kylin (x86_64) | [edgesignal-remote_12.0.0_amd64.deb](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/edgesignal-remote_12.0.0_amd64.deb) | 39.5 MB | `.deb` 安装包 |
| **Linux / 银河麒麟** | 飞腾 / 鲲鹏 / ARM64 (Kylin V10) | [edgesignal-remote_12.0.0_arm64.deb](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/edgesignal-remote_12.0.0_arm64.deb) | 38.0 MB | ARM64 `.deb` 安装包 |
| **Linux 通用包** | 任意 Linux 发行版 (x86_64 / ARM64) | [linux-x64.tar.gz](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/edgesignal-remote-12.0.0-linux-x64.tar.gz) / [linux-arm64.tar.gz](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/edgesignal-remote-12.0.0-linux-arm64.tar.gz) | ~39 MB | 解压运行 `./install.sh` |
| **Android** | Android 7.0+ (控制+被控) | [EdgeSignal-Remote-Android.apk](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-Android.apk) | 0.1 MB | 支持手机控电脑 & 电脑控手机 |
| **iOS (iPhone/iPad)** | iOS 14+ / iPadOS | [iOS.mobileconfig](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-iOS.mobileconfig) / [XcodeSource.zip](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/EdgeSignal-Remote-iOS-XcodeSource.zip) / [生成脚本](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/generate_ios_mobileconfig.ps1) | 0.1 MB | 免签描述文件 + SwiftUI 工程 |

### 2. 私有化中转服务端下载（跨公网连接时部署）

| 服务器平台 | 适用架构 | 部署包下载（直链） | 大小 |
| :--- | :--- | :--- | :---: |
| **Linux / 银河麒麟 (x64)** | Ubuntu / Debian / CentOS / Kylin x86_64 | [edgesignal-relay-linux-x64.tar.gz](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/edgesignal-relay-linux-x64.tar.gz) | 39.5 MB |
| **Linux / 银河麒麟 (ARM64)** | 飞腾 / 鲲鹏 / ARM64 | [edgesignal-relay-linux-arm64.tar.gz](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/edgesignal-relay-linux-arm64.tar.gz) | 38.0 MB |
| **Windows Server (x64)** | Windows Server 2016/2019/2022 | [edgesignal-relay-win-x64.zip](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/edgesignal-relay-win-x64.zip) | 40.1 MB |

### 3. 完整性校验与代码签名公钥
- [SHA256SUMS.txt](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/SHA256SUMS.txt) | [SHA256SUMS.txt.p7s](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/SHA256SUMS.txt.p7s) | [W_LEI-CodeSign-Public.cer](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest/download/W_LEI-CodeSign-Public.cer)
- 验签方法与自签运行提示详见 [SECURITY.md](./SECURITY.md)

---

## 快速上手

### 1. 局域网免部署直连（10 秒即用）
1. 两台设备安装对应客户端；
2. 被控端打开 **This PC (Host)** 开启被控开关，查看本机局域网地址（默认 `:5588`）或点击 **Mobile QR Code** 生成扫码二维码；
3. 控制端在 **Direct LAN** 输入 `IP:5588`（或浏览器直接访问 `http://<IP>:5588`）即可秒级建立超低延迟远控。

### 2. 1 分钟部署企业私有化中转服务端（Linux / 银河麒麟）
> 放行防火墙 **TCP `8080`**（或 Nginx HTTPS 反代 `443`）与 **UDP `3478`**（内置 P2P STUN 端口）：

```bash
mkdir -p ~/edgesignal-setup && cd ~/edgesignal-setup
tar -xzf edgesignal-relay-linux-x64.tar.gz
chmod +x edgesignal-relay install_relay.sh

key=$(openssl rand -hex 32)
pass=$(openssl rand -hex 18)
echo "Cluster Key: $key"
echo "Admin Pass : $pass"

sudo RELAY_PORT=8080 \
     RELAY_STUN_PORT=3478 \
     RELAY_CLUSTER_KEY="$key" \
     RELAY_ADMIN_USER="admin" \
     RELAY_ADMIN_PASSWORD="$pass" \
     ./install_relay.sh ./edgesignal-relay
```
> 完整 Docker Compose 部署、Nginx HTTPS/WSS 反向代理配置、各端权限设置与故障排查请阅读：
> - [📘 01 - EdgeSignal Remote 产品功能说明书](./docs/01-EdgeSignal-Remote-产品功能说明书.md)
> - [📗 02 - EdgeSignal Remote 私有化部署与运维指南](./docs/02-EdgeSignal-Remote-私有化部署与运维指南.md)

---

## 试用政策与商业定价

### 1. 90 天全功能免费试用（先用满意再买单）
- 下载安装或自行私有化部署后自动开启 **90 天完整功能试用**（不限在线设备数、无需注册、无需预填授权码，最后 15 天自动提醒）。
- 90 天期满后远程转发自动暂停，管理后台与历史账号数据完整保留；授权采用 **ECDSA P-256 非对称硬件指纹离线签名**，支持 **100% 纯内网离线激活**（`ES2-...` 授权码或 `.eslic` 文件），无需连接任何外网授权服务器。

### 2. 商业授权与服务价目表（透明定价 · 拒绝按台收年租）

| 版本 / 服务 | 适用场景 | 首发推广价 | 包含权益 |
| :--- | :--- | :---: | :--- |
| **个人 / 小工作室版** | 个人运维、家庭 NAS、小型工作室（≤ 20 台在线设备） | **¥99 / 年**<br>或 **¥299 永久买断** | 单台中转服务器离线授权、不限速不限流量、支持全端连接与免安装 Web 端 |
| **中小企业版（推荐）** | 20～200+ 台设备公司、IT 部门、工控/机房运维 | **¥899 / 年**<br>或 **¥2,499 永久买断** | 单台中转**不限设备数**离线授权 + 白标自定义企业 Logo + `deploy-policy.json` 加密隐藏策略下发 + 1 年版本免费更新 |
| **省心远程代部署服务** | 没空折腾 Linux / Docker / Nginx / HTTPS 证书的团队 | **¥399 / 次** | 远程协助在您的云服务器或内网机房完成中转部署、HTTPS 域名证书配置及全端联调（购买企业永久买断版**免费赠送一次**） |
| **OEM 品牌贴牌 / 企业定制** | 自动化设备商、弱电/软件集成商、政企项目交付 | **¥5,000 起**<br>（按需求报价） | 定制专属软件名称、图标、安装包与内置服务器策略，可提供非独占源码授权与专属技术对接 |

### 3. 购买授权 / 预约代部署 / OEM 合作
- **官方联系邮箱**：`247767189@qq.com` / `dfmcwlcn@gmail.com`（来信可索取微信/企业微信直接一对一沟通，发送软件/后台里的机器码 `ES-XXXX-...` 即可快速签发授权）
- **问题反馈与需求建议**：欢迎直接在本仓库提交 [**Issues**](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/issues)

> 如果这个工具解决了你的内网/工控/私有化远控痛点，欢迎点亮右上角 **Star ⭐** 支持作者持续迭代！
