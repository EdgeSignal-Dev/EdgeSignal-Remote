# 安全说明与安装包完整性校验 (Security & Verification)

## 1. 数据隐私与零第三方云承诺

EdgeSignal Remote 采用 **100% 私有化架构**：
- **局域网模式**：控制端与被控端直接点对点通信，不连接任何外网服务器。
- **私有中转模式**：企业将 `edgesignal-relay` 部署在自有服务器或内网机房，账号凭证、设备列表、连接日志与屏幕视频流均仅流经您自己的服务器（或两端 P2P 直连），不经过任何第三方公有云。

---

## 2. 安装包 SHA-256 哈希校验

请务必从本仓库官方 [**Releases**](https://github.com/EdgeSignal-Dev/EdgeSignal-Remote/releases) 下载安装包，并与同版本发布的 `SHA256SUMS.txt` 核对哈希值，确保文件未被篡改。

### Windows (PowerShell)
```powershell
Get-FileHash .\EdgeSignal-Remote-Setup-Win-x64.exe -Algorithm SHA256
```
将输出的 `Hash` 值（不区分大小写）与 `SHA256SUMS.txt` 中对应行比对一致即可。

### Linux / 银河麒麟 / macOS
```bash
# Linux / 银河麒麟
sha256sum edgesignal-remote_12.0.0_amd64.deb

# macOS
shasum -a 256 EdgeSignal-Remote-macOS-arm64.zip
```

---

## 3. 代码签名公钥说明

Releases 中附带以下公开验证文件（仅含公开证书与签名，不含私钥）：
- `W_LEI-CodeSign-Public.cer`：官方代码签名公钥证书
- `SHA256SUMS.txt.p7s`：针对 `SHA256SUMS.txt` 的 PKCS#7 数字签名

Windows 发行包及脚本均已使用该证书签名。由于自签/独立开发者证书尚未购买昂贵的 EV 商业根证书，Windows SmartScreen 或 macOS Gatekeeper 首次运行可能会弹出未知发布者提示：
- **Windows**：确认 `SHA256` 校验无误后，点击“更多信息 → 仍要运行”。
- **macOS**：首次打开可右键点击应用选择“打开”，或参考 [部署指南](./docs/02-EdgeSignal-Remote-私有化部署与运维指南.md) 执行 `xattr -cr`。

---

## 4. 安全漏洞反馈

如果您在使用过程中发现任何安全隐患或漏洞，请勿直接在公开 Issue 中披露利用细节，欢迎直接通过邮件联系作者，我们将优先响应并修复：
- `247767189@qq.com`
- `dfmcwlcn@gmail.com`
