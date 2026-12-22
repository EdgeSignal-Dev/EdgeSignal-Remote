# EdgeSignal Remote 私有化部署与全端运维指南 (v12.0)

> **适用版本**：EdgeSignal Remote v12.0  
> **免费试用**：私有化部署开箱即享 **90 天免费全功能试用**  
> **商业授权购买与技术支持**：`247767189@qq.com` / `dfmcwlcn@gmail.com`

---

## 一、部署前准备与环境要求

### 1. 服务器硬件建议
| 团队规模 | 在线被控主机数 | 推荐配置 | 推荐公网带宽 |
| :--- | :---: | :--- | :--- |
| 小型团队 / 试用 | 1 ~ 30 台 | 1 核 CPU / 1 GB 内存 / 10 GB 硬盘 | 3 ~ 5 Mbps（支持 P2P 打洞更省带宽） |
| 中型企业 | 30 ~ 200 台 | 2 核 CPU / 4 GB 内存 / 20 GB 硬盘 | 10 ~ 20 Mbps |
| 大型政企 / 集团 | 200+ 台 | 4 核 CPU / 8 GB 内存 / 40 GB 硬盘 | 30+ Mbps 或多节点集群 |

### 2. 支持的服务器操作系统
- **Linux x86_64**：Ubuntu 20.04/22.04/24.04、Debian 11/12、CentOS 7/8/9、Rocky Linux、AlmaLinux、openEuler
- **国产信创（银河麒麟 / 统信）**：银河麒麟 Kylin V10（**x86_64 海光/兆芯/Intel** 与 **ARM64 飞腾/鲲鹏** 双架构原生支持）、统信 UOS
- **Windows Server**：Windows Server 2016 / 2019 / 2022（x64）

### 3. 防火墙与安全组端口清单
请在云服务器安全组及系统防火墙中放行以下端口：
- **TCP `8080`**（或反向代理后的 **TCP `80` / `443`**）：Web 门户、管理后台 `/admin`、客户端 API 与加密中转隧道；
- **UDP `3478`**（推荐放行）：内置 WebRTC P2P STUN 打洞端口，放行后两端网络条件允许时可直连，大幅降低服务器流量费用。

---

## 二、私有化中转服务端部署（三种方式任选其一）

从 `Website-Upload-Packages/SelfHosted-Relay/` 中根据服务器架构获取对应部署包：
- Linux / 麒麟 x86_64：`edgesignal-relay-linux-x64.tar.gz`
- 银河麒麟 / Linux ARM64（飞腾/鲲鹏）：`edgesignal-relay-linux-arm64.tar.gz`
- Windows Server x64：`edgesignal-relay-win-x64.zip`

### 方式一：Linux / 银河麒麟裸机一键脚本部署（推荐，最快 1 分钟）

```bash
# 1. 上传并解压部署包（ARM64 麒麟请替换为 edgesignal-relay-linux-arm64.tar.gz）
mkdir -p ~/edgesignal-setup && cd ~/edgesignal-setup
tar -xzf edgesignal-relay-linux-x64.tar.gz
chmod +x edgesignal-relay install_relay.sh

# 2. 自定义端口、集群密钥与初始管理员密码并一键安装为 systemd 系统服务
sudo RELAY_PORT=8080 \
     RELAY_STUN_PORT=3478 \
     RELAY_CLUSTER_KEY="YOUR-SECRET-CLUSTER-KEY-2026" \
     RELAY_ADMIN_USER="admin" \
     RELAY_ADMIN_PASSWORD="YourStrongPassword@2026" \
     ./install_relay.sh ./edgesignal-relay
```

部署完成后验证运行状态：
```bash
sudo systemctl status edgesignal-relay
curl -s http://127.0.0.1:8080/relay-api/health
```
返回 `"ok": true` 即表示部署成功！服务已自动配置开机自启，数据持久化存储在 `/opt/edgesignal-relay/data`。

---

### 方式二：Docker Compose 容器化部署（3 分钟上线）

确保服务器已安装 Docker 与 Docker Compose 插件：

```bash
mkdir -p /opt/edgesignal-docker && cd /opt/edgesignal-docker
tar -xzf edgesignal-relay-linux-x64.tar.gz

# 编辑 docker-compose.yml 修改 RELAY_CLUSTER_KEY 和 RELAY_ADMIN_PASSWORD
nano docker-compose.yml

# 构建并后台启动
docker compose up -d --build

# 查看启动日志（包含本机硬件机器码、初始管理员账号与 90 天试用状态）
docker compose logs -f
```

> **重要提示**：`docker-compose.yml` 中已默认挂载 `- /etc/machine-id:/etc/machine-id:ro` 与 `- ./data:/app/data`，请勿删除这两行映射，以保证容器重启或升级后硬件机器码、用户数据与授权信息完全不变。

---

### 方式三：Windows Server 部署

1. 解压 `edgesignal-relay-win-x64.zip` 到 `C:\EdgeSignalRelay\`；
2. 编辑 `start_relay.bat`，修改 `RELAY_PORT`、`RELAY_CLUSTER_KEY` 与 `RELAY_ADMIN_PASSWORD`；
3. 在 Windows 防火墙放行 TCP `8080` 与 UDP `3478`；
4. 双击 `start_relay.bat` 启动（生产环境可使用 NSSM 注册为 Windows 系统服务后台运行）。

---

## 三、生产级 HTTPS / WSS 域名配置（强烈建议）

为了保障公网传输加密，并确保 **浏览器剪贴板、WebCodecs 硬件解码及苹果 iOS 免签入口** 达到最佳体验，建议配置域名 + Nginx HTTPS 反向代理：

1. 将域名（如 `remote.yourdomain.com`）解析至中转服务器公网 IP；
2. 申请免费 SSL 证书（以 Certbot 为例）：
   ```bash
   sudo apt install -y nginx certbot python3-certbot-nginx
   sudo certbot certonly --nginx -d remote.yourdomain.com
   ```
3. 使用部署包内附带的 `nginx-https.conf` 模板（已配置 WebSocket `Upgrade` 升级头、关闭缓冲、取消上传大小限制与 3600s 长连接超时）：
   ```bash
   sudo cp nginx-https.conf /etc/nginx/sites-available/edgesignal.conf
   # 将文件中的 remote.yourdomain.com 替换为你的实际域名
   sudo ln -sf /etc/nginx/sites-available/edgesignal.conf /etc/nginx/sites-enabled/
   sudo nginx -t && sudo systemctl reload nginx
   ```
4. 配置完成后即可通过 `https://remote.yourdomain.com/` 与 `https://remote.yourdomain.com/admin` 安全访问！

---

## 四、首次登录后台与初始化配置

1. 浏览器打开：`https://remote.yourdomain.com/admin`（或 `http://<服务器IP>:8080/admin`）；
2. 使用部署时设置的管理员账号登录（默认：`admin` / `EdgeSignal@2026`）；
3. **立即完成以下 3 项安全初始化**：
   - 在 **Accounts & Access Control** 区域为团队成员创建独立账号，并重置管理员默认密码；
   - 在 **Portal Branding** 区域按需自定义企业名称或保持默认 **EdgeSignal Remote** 品牌；
   - 在 **License & 90-Day Trial Management** 区域查看服务器硬件机器码（`ES-XXXX-XXXX-XXXX-XXXX-XXXX`）与 90 天免费试用剩余天数。

---

## 五、全端软件安装与对接私有服务器

所有客户端安装包均位于 `Website-Upload-Packages/` 目录，可直接上传到你的官网下载页提供给用户：

### 1. Windows（Win7 SP1 ~ Win11，32位 / 64位）
- **安装版**：运行 `EdgeSignal-Remote-Setup-Win-x64.exe`（32位系统选 `Win-x86.exe`），按向导完成安装；亦可直接分发绿色便携版 `EdgeSignal-Remote-Portable-Win-x64.exe`。
- **连接私有中转服务器**：
  1. 打开 **EdgeSignal Remote** -> 左侧切换到 **Settings & Relay**；
  2. 在 `Private Relay Server URL(s)` 填入你的私有服务器地址（如 `https://remote.yourdomain.com` 或 `http://1.2.3.4:8080`）；
  3. 填入与服务器一致的 `Cluster Key` -> 点击 **Save Settings & Reconnect**；
  4. 切换到 **This PC (Host)** 即可看到状态变为绿色 `Relay Online`，并展示本机 9 位识别码与访问密码；
  5. 切换到 **Remote Control** 登录你的中转账号，即可远程控制任意在线设备（若仅在局域网内使用，可不填 Relay URL，直接输入目标 `IP:5588` 即可直连）。

### 2. 银河麒麟 Kylin V10 / Linux 桌面（x86_64 & ARM64）
- **方式 A（`.deb` 安装，适用于银河麒麟桌面版 / Ubuntu / Debian / 统信 UOS）**：
  ```bash
  # x86_64 架构
  sudo dpkg -i edgesignal-remote_12.0.0_amd64.deb
  # 飞腾 / 鲲鹏 ARM64 银河麒麟
  sudo dpkg -i edgesignal-remote_12.0.0_arm64.deb

  # 推荐安装 X11 截屏与键鼠控制依赖（使 Linux/麒麟完美支持作为被控端）
  sudo apt update && sudo apt install -y ffmpeg xdotool
  ```
- **方式 B（`.tar.gz` 通用安装，适用于所有 Linux 发行版）**：
  ```bash
  tar -xzf edgesignal-remote-12.0.0-linux-x64.tar.gz   # ARM64 请换 arm64 包
  chmod +x install.sh && ./install.sh
  ```
- **启动运行**：在系统应用菜单点击 **EdgeSignal Remote**，或在终端执行 `edgesignal-remote`（纯服务器无桌面环境可加 `--headless` 后台运行），自动打开本地一体化控制台 `http://127.0.0.1:5588/console`。

### 3. macOS（Apple Silicon M1~M4 & Intel）
1. 下载对应架构的 `EdgeSignal-Remote-macOS-arm64.zip`（M 芯片）或 `EdgeSignal-Remote-macOS-x64.zip`（Intel）；
2. 解压后将 `EdgeSignal Remote.app` 拖入 `/Applications`（应用程序）；
3. 首次启动（未经过 Apple 公证时），右键应用选择“打开”，或在终端执行：
   ```bash
   xattr -cr "/Applications/EdgeSignal Remote.app"
   chmod +x "/Applications/EdgeSignal Remote.app/Contents/MacOS/EdgeSignalRemote"
   ```
4. 若需作为**被控端**让他人控制这台 Mac，请在 **系统设置 -> 隐私与安全性** 中为 EdgeSignal Remote 授予 **屏幕录制** 与 **辅助功能** 权限。

### 4. Android（控制端 + 被控端一体化 APK）
1. 下载并安装 `EdgeSignal-Remote-Android.apk`；
2. **手机控制电脑（Control）**：切换到 **Relay Server** 标签填入你的私有中转 URL 并登录，或直接在 **Control** 标签输入局域网电脑 `IP:5588` 发起控制；
3. **电脑控制手机（This Device）**：切换到 **This Device** 标签 -> 点击 **Start Sharing This Device** 授予录屏权限 -> 如需远程点击操作，点击 **Enable Touch Control (Accessibility)** 开启“EdgeSignal Remote Control Service”无障碍服务，随后电脑浏览器打开界面显示的 `http://<手机IP>:5589` 即可操控安卓手机。

### 5. Apple iOS（iPhone / iPad）
- **免签 WebClip 快速部署**：
  1. 用文本编辑器打开 `EdgeSignal-Remote-iOS.mobileconfig`，将其中的 `https://remote.yourdomain.com/` 替换为你的私有化服务器 HTTPS 域名；
  2. 将修改后的 `.mobileconfig` 放到官网或私有服务器供 iPhone/iPad 的 Safari 下载；
  3. 下载后进入 iPhone **设置 -> 通用 -> VPN 与设备管理**，点击安装 `EdgeSignal Remote` 描述文件，主屏幕即生成带 EdgeSignal 图标的全屏独立应用。
- **原生 App 打包**：如需通过企业签 / TestFlight / App Store 发布原生 `.ipa`，请使用 `EdgeSignal-Remote-iOS-XcodeSource.zip` 在 macOS Xcode 中配置你的 Apple Developer Team ID 进行归档签名。

---

## 六、90 天免费试用与商业授权激活步骤

1. **免费 90 天**：部署或安装完成后自动开始 90 天倒计时，全部远程控制与中转功能无限制使用。
2. **获取机器码**：
   - **私有化中转服务器**：登录 `https://remote.yourdomain.com/admin`，在顶部 **License & 90-Day Trial Management** 卡片复制 `Server Hardware Machine Code`（如 `ES-A1B2-C3D4-E5F6-7890-1234`）；
   - **单机桌面端**：打开 EdgeSignal Remote -> 左侧 **License & Trial** -> 点击 **Copy Machine Code**。
3. **购买商业授权**：将机器码与所需授权期限（按年 / 多年 / 永久买断）发送至官方邮箱：
   - **`247767189@qq.com`**
   - **`dfmcwlcn@gmail.com`**
4. **离线激活**：收到以 `ES2-` 开头的签名授权码（或 `.eslic` 文件）后，粘贴至对应管理后台或客户端激活框点击 **Activate License** 即可立即生效。
   - 授权码采用 ECDSA P-256 非对称签名并与该计算机硬件严格绑定，**更换或复制到其他计算机将无法使用**；如需硬件迁移请联系官方邮箱处理。

---

## 七、日常运维、备份与常见问题排查

### 1. 数据备份与平滑升级
- 中转服务器所有账号、品牌与授权数据均保存在 `/opt/edgesignal-relay/data/relay_store.json`（及 `custom_logo.bin`）。
- 升级新版时，先备份 `/opt/edgesignal-relay/data`，再重新运行 `./install_relay.sh ./edgesignal-relay` 即可无缝保留全部历史数据与授权。

### 2. 常见故障排查
| 现象 | 排查要点与解决方法 |
| :--- | :--- |
| 被控端显示 `Relay Offline` | 检查客户端填写的 `Relay URL` 端口是否通畅、`Cluster Key` 是否与服务端 `--cluster-key` 完全一致；在服务器执行 `curl http://127.0.0.1:8080/relay-api/health` 确认服务存活。 |
| 画面连接上但无法走 P2P 只能中转 | 检查服务器安全组与防火墙是否放行 **UDP `3478`**；部分严格对称型 NAT 运营商网络会自动安全回落至 WebSocket 中转，不影响正常使用。 |
| Win7 电脑点连接时提示缺少 WebView2 | 无需担心，EdgeSignal Remote 已内置自动容错，缺少 WebView2 时会自动调用系统默认浏览器（推荐 Chrome/Edge/360极速）打开远程桌面。 |
| Linux / 银河麒麟被控端画面黑屏或无法点击 | 确认已安装 `ffmpeg` 和 `xdotool`（`sudo apt install -y ffmpeg xdotool`），并确认在图形桌面登录会话下运行（Wayland 桌面建议安装 `grim` 或切换至 X11 会话）。 |
| 提示 `System Clock Anomaly Detected` | 检测到本机系统时间被大幅回调，请将系统时钟恢复为准确当前时间（开启 NTP 自动校时），或激活正式商业授权码。 |
| 提示 `License Bound to Another Computer` | 当前输入的授权码绑定的是另一台机器的硬件指纹，无法跨机复用，请发送本机机器码至 `247767189@qq.com` 或 `dfmcwlcn@gmail.com` 获取匹配授权。 |
