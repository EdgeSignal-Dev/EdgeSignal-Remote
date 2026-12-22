# EdgeSignal Remote v12.0

> **全平台一体化 · 100% 私有化部署 · 超低延迟跨平台远程控制与运维平台**  
> **All-in-One, 100% Self-Hosted, Ultra-Low-Latency Remote Desktop & IT Operations Platform**

[![Version](https://img.shields.io/badge/version-v12.0-blue.svg)](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Kylin%20V10%20%7C%20Android%20%7C%20iOS%20%7C%20Web-brightgreen.svg)](#全平台下载-v120)
[![Trial](https://img.shields.io/badge/trial-90%20Days%20Full%20Free-orange.svg)](#试用与商业授权)
[![License](https://img.shields.io/badge/license-Commercial%20%2F%2090--Day%20Trial-lightgrey.svg)](./LICENSE)

**EdgeSignal Remote** 是一款专为企业 IT 运维、政企信创、工业控制、工作室与极客个人打造的新一代**控被控一体化、100% 可私有化部署**的远程控制软件。  
所有安装包**开箱即享 90 天全功能免费试用（不限功能、无需注册、无需连第三方云）**，支持**局域网零配置直连**、**WebRTC P2P UDP 打洞热切**与**多节点高可用私有化中转**，彻底告别公有云限速、高额流量费与数据合规风险。

---

## 核心功能全景

### 1. 超低延迟音视频与三层自适应解码引擎
- **Windows 双采集引擎 + 零空闲功耗**：
  - **Win8 / Win10 / Win11**：采用 **DXGI Desktop Duplication GPU 硬件级脏矩形与移动矩形采集**，仅拷贝屏幕变化区域；纯鼠标移动不触发重编码；
  - **Win7 SP1 / 锁屏 / UAC / 虚拟显卡**：自动无缝回退零分配 **GDI 64×64 块级差分扫描引擎**，老旧办公机与工控机同样流畅稳跑；
  - 静态画面或无连接时自动休眠，**0 CPU / 0 带宽占用**。
- **内置零依赖 OpenH264 实时编码 + JPEG / WebP 并行脏块编码**：
  - 内嵌 Cisco **OpenH264 v2.5.0**（x64/x86 原生自带，Win7 开箱即用），专为屏幕文字清晰度优化的实时编码模式（0 B 帧、低延迟），支持运行中热切编码、帧率、画质与缩放比例；
  - **智能码率与分辨率自适应**：中转通道自动限幅省带宽（最高 `1920×1200` / `3.5 Mbps`），局域网与 P2P 直连自动释放高画质（最高 `2560×1440` / `16 Mbps`）；
  - **6 档一键画质预设 + 精细微调**：内置 `H.264 流畅推荐` / `H.264 超清` / `H.264 低带宽` / `JPEG 清晰办公` / `JPEG 60FPS 高刷` / `WebP 压缩脏块`，并支持 `10~60 FPS`、`35~96` 画质、`50%~100%` 缩放自由拖动。
- **浏览器三层自适应 H.264 解码 + 滑动窗口背压流控**：
  - **L1 硬件直解**：优先使用浏览器 **WebCodecs `VideoDecoder`** 硬件加速直出 Canvas；
  - **L2 纯 JS fMP4 + MSE 硬解**：内置 Annex-B 转 fMP4 封装器，即便在**明文 HTTP 内网环境**也能启用 GPU 硬解并自动追帧；
  - **L3 自动降级 JPEG 脏块**：任意老旧浏览器永不黑屏；配合滑动窗口 ACK 背压机制，弱网不堆积延迟、画面始终跟手。

### 2. 三重网络通道：局域网直连 · WebRTC P2P 热切 · 多节点私有中转
- **局域网免中转极速直连**：无需搭建服务器，直接输入 `IP:5588` 或用手机扫描软件内置的**多网卡局域网二维码**即可秒连；本地端口冲突自动顺延探测。
- **WebRTC P2P UDP 打洞无感热切（3 独立数据通道）**：
  - 私有中转建链后在后台静默尝试 P2P 打洞（完全不拖慢首帧秒开），中转服务端原生内置 **RFC 5389 双栈 IPv4/IPv6 STUN 服务**（UDP `3478`）；
  - 独创 **3 条独立 WebRTC DataChannel**：`video`（有序视频流，超 32KB 自动分片重组）、`mouse`（无序零队头阻塞，鼠标丝滑跟手）、`ctrl`（可靠控制、键鼠点击、剪贴板与 ACK）；
  - 打洞成功后自动热切至点对点直连（**中转流量归零 + 自动提速至高码率**），网络抖动断链毫秒级无感回退中转隧道并自动补发关键帧。
- **多节点高可用私有中转 + 双栈智能去重**：
  - 客户端与被控端均支持配置**多个私有中转地址**，启动时并发测速并自动识别去重同一物理机的 **IPv4 / IPv6 双栈与多域名别名**，防止重复连接互踢，按最低延迟自动故障切换；
  - 自动绕过本机系统代理（如 Clash / 公司代理），防止隧道掉线；
  - **二进制 WebSocket 反向多路复用隧道**：单条出站 WebSocket 承载全部 HTTP/WebSocket 远控与大文件流，被控电脑**无需开放任何入站防火墙端口**。

### 3. 一体化桌面工作台与沉浸式 Web 远控工具箱
- **控被控二合一工作台（免 UAC 提权 · 免预装 .NET）**：
  - 一个软件同时作为**控制端**与**被控端**，一键开关本机被控权限与强断全部来访会话，关闭窗口最小化至系统托盘后台常驻，支持开机静默自启；
  - **高效设备簿管理**：在线设备实时列表（自动刷新）+ **★ 收藏夹（离线也保留）** + **最近连接记录** + 自定义设备备注别名 + 密码记忆 + 实时检索；
  - **内嵌 WebView2 独立远控视窗**：支持 `F11` 全屏、原生剪贴板零弹窗同步，Win7 缺少 WebView2 时自动回退系统默认浏览器打开。
- **悬浮胶囊工具栏（支持自动隐藏）与实时性能 HUD**：
  - **多显示器无缝切换**：自动识别多显卡多物理屏并标注主屏，顶部一键切屏并同步重映射鼠标坐标；
  - **实时性能遥测 HUD**：实时展示采集与解码引擎、通道类型（`⚡P2P` / `Relay` / `LAN`）、RTT 延迟、解码耗时、FPS、实时带宽与分辨率；
  - **Fit 自适应缩放 / 1:1 像素原比例**、**仅观看防误触模式（Read-Only）**（生产/工控主机巡检必备）、**一键无损 PNG 高清截图**；
  - 内置 **局域网主机管理器 (`/manage`)**：支持设备分组备注、单个/批量 Ping 测延迟、JSON 配置导入导出备份。
- **精准键鼠、13 种光标形态同步与双向剪贴板**：
  - 支持 5 键鼠标（左/中/右/侧键 X1/X2）、垂直与水平滚轮、**13 种 Windows 真实光标样式 50ms 实时同步**；
  - 完整物理键码映射 + 切窗/断线自动释放按键（彻底告别卡键）+ **中文/Unicode 直接注入（不覆盖远程剪贴板）**；
  - **双向透明剪贴板同步**：支持本地 `Ctrl+V` 无感粘贴（明文 HTTP 内网同样可用）与被控端剪贴板自动回传，侧边栏支持“直接键入 / 写入并粘贴 / 手动拉取”。
- **无限体积远程文件管理器**：
  - 快捷定位桌面、文档、下载及全部本机磁盘分区，支持文件名实时搜索、新建文件夹、删除、支持断点续传（HTTP Range）的流式下载；
  - **支持全局拖拽上传**：把本地文件直接拖到远程桌面画面即可上传至当前目录（带实时进度条与 `MB/s` 传输速度，无文件大小上限，同名自动加时间戳防覆盖）。
- **系统快捷指令、主机硬件监控与远程电源控制**：
  - 一键发送 `Win+D`（显示桌面）、`Ctrl+Shift+Esc`（任务管理器）、`Alt+Tab`、`Win+E`、`Win+R`、`Win+L`（锁屏）、`Ctrl+C/V/Z` 与释放卡键；
  - **实时主机状态监控**：每 2.5 秒刷新远程主机 **CPU 占用、内存占用、各磁盘分区剩余空间、开机运行时长与当前连接数**；
  - 支持带二次确认的**远程强制重启 / 关机**。
- **虚拟键盘 & 移动端触控双模式**：
  - 内置完整 6 行 QWERTY 屏幕虚拟键盘（支持 `Ctrl/Alt/Shift/Win` 粘滞组合键 + 中文文本发送栏）；
  - 手机/平板访问自动弹出底部操作栏，支持**直接触控（Tap Mode）**与**虚拟触控板（Trackpad 1.45× 加速 + 虚拟光标 + 双指右键/双指滚轮）**一键切换。

### 4. 全端原生覆盖（含国产信创与安卓双向控管）
| 平台 | 支持系统与架构 | 控制端 | 被控端 | 特色能力 |
| :--- | :--- | :---: | :---: | :--- |
| **Windows** | Win7 SP1 ~ Win11 (`x64` / `x86`) | ✅ | ✅ | DXGI/GDI 双引擎、OpenH264 硬/软编、WebView2 独立视窗、系统托盘与开机自启、安装版/绿色便携版 |
| **银河麒麟 / Linux** | Kylin V10 / 统信 UOS / Ubuntu / Debian / CentOS / openEuler (`x86_64` & `ARM64` 飞腾/鲲鹏) | ✅ | ✅ | 单文件零 .NET 依赖、支持 `--headless` 纯服务端后台运行；自动适配 `ffmpeg(X11)` / `grim(Wayland)` / `import` / `scrot` + `xdotool`；内置 5 标签一体化控制台 |
| **macOS** | macOS 12+ (`Apple Silicon M1~M4` & `Intel x64`) | ✅ | ✅ | 原生 `.app` 应用包、CoreGraphics 原生鼠标滚轮注入 + `screencapture` 静默采集、内置 5 标签控制台 |
| **Android** | Android 7.0+ (`APK`) | ✅ | ✅ | 控制端支持多中转聚合、收藏备注与系统下载管理器；被控端支持 `MediaProjection` 录屏 + 无障碍服务远程点击/返回/主页/多任务（内置 `:5589` 直连服务） |
| **iOS** | iOS 14+ / iPadOS | ✅ | — | 免越狱免签 `.mobileconfig` 一键桌面全屏运行 + 自定义域名脚本；另附完整原生 **SwiftUI + WKWebView Xcode 工程** |
| **Web 浏览器** | Chrome / Edge / Firefox / Safari | ✅ | — | 免安装，打开私有门户 `/` 或直连 `IP:5588` 即可完整远程控制 |

### 5. 企业级安全治理、零暴露部署与私有化中转后台
- **独立单文件中转服务端 (`edgesignal-relay`)**：支持 Linux / 银河麒麟（`x64` / `ARM64` 一键 `systemd` 脚本与 Docker Compose）及 Windows Server，内置 Web 门户 (`/`)、管理后台 (`/admin`) 与 STUN 打洞服务，支持**自定义企业名称、副标题与品牌 Logo（白标化）**。
- **团队 RBAC 权限与离职员工毫秒级踢断**：
  - 账号密码采用 10 万次 PBKDF2-SHA256 随机盐哈希存储；
  - 管理员可直接在桌面客户端 `Team & Users` 页或网页 `/admin` 后台创建员工账号、重置密码、停用或删除；**停用/删号瞬间作废全部 Token 与会话，并毫秒级强断正在进行的 WebSocket 远控连接**。
- **防暴力破解与集群接入隔离**：单 IP 连续 5 次输错设备访问密码自动锁定 3 分钟；支持自定义 `--cluster-key` 集群接入密钥与中转信任签名校验。
- **管理员锁定 & 加密部署策略 (`deploy-policy.json`)**：
  - 管理员可在客户端设置 **Admin PIN 锁**，隐藏服务器地址与集群密钥并用 **AES-256-GCM 加密封装**，自动清除本地明文配置；
  - 支持一键导出加密的 **`deploy-policy.json`**，随安装包静默下发到公司全部电脑，员工无需手动配置且无法查看或篡改企业中转服务器地址。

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
- 验签方法与安全说明见 [SECURITY.md](./SECURITY.md)

---

## 快速上手

### 1. 局域网免部署直连（10 秒即用）
1. 两台设备安装对应客户端；
2. 被控端打开 **This PC (Host)** 开启被控开关，查看本机局域网地址（默认 `:5588`）或点击 **Mobile QR Code** 生成扫码连接二维码；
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

## 试用与商业授权

- **免费全功能试用 90 天**：下载安装或私有化部署后自动开启 **90 天完整功能试用**（不限在线设备数、无需预申请授权码，最后 15 天自动提醒）。
- **纯离线 ECDSA P-256 硬件绑定商业授权**：
  - 90 天期满后远程转发自动暂停，管理后台与历史账号数据完整保留；
  - 授权码采用非对称数字签名严格绑定目标计算机/服务器硬件指纹（自动剔除 Docker/VMware/VPN 等虚拟网卡），支持 **100% 纯内网离线激活**（`ES2-...` 授权码或 `.eslic` 文件导入），无需连接外网授权服务器；
  - 支持 **30 天 / 90 天 / 1 年 / 2 年 / 3 年 / 自定义期限** 或 **永久买断**，支持企业私有化部署协助、OEM 白标定制与大客户批量采购。

### 授权购买 / 技术支持 / 商务合作
- 官方邮箱：`247767189@qq.com` / `dfmcwlcn@gmail.com`
- 反馈 Bug 与功能建议：欢迎提交 [**Issues**](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/issues)

> 觉得好用的话，欢迎点亮右上角 **Star ⭐** 支持作者持续更新！
