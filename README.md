## 🚀 lunes host 自动登录续期（GitHub Actions）

这是一个基于 GitHub Actions 的自动化脚本，用于定时登录自动续期[lunes host](https://betadash.lunes.host/) 应用。

⚠️ 有cf盾,太垃圾的机房节点可能过不了，建议用稍微干净点的节点  [B2proxy住宅代理](https://www.b2proxy.com/signup?code=0F5133)

━━━━━━━━━━━━━━━━━━━━━━

🔐 Secrets 配置说明

| Secret 名称         | 是否必填 | 说明                                              |
|---------------------|----------|---------------------------------------------------|
| LUNES_EMAIL     | ✅ 必填  | lunes 登录邮箱                                    |
| LUNES_PASSWORD  | ✅ 必填  | lunes 登录密码                                    | 
| NODE_LINK       | ❌ 可选  | 一条完整的 VLESS、VMess、Trojan 或 SOCKS5 分享链接，由 Xray 运行 |
| NODE_CERT_SHA256 | 自签证书节点按需填写 | 证书 SHA-256 指纹，可复制 v2rayN 中已验证可用的值 |
| TG_BOT_TOKEN    | ❌ 可选  | Telegram Bot Token（用于发送通知）                     |
| TG_CHAT_ID      | ❌ 可选  | Telegram Chat ID（接收通知的用户或群组 ID）              |

━━━━━━━━━━━━━━━━━━━━━━
### 代理格式（确认在v2rayN里使用正常的节点）

`NODE_LINK` 支持以下任意一种代理协议的完整分享链接（不配置则直连）：

- **VLESS**：`vless://uuid@server:port?security=tls&sni=...&type=xhttp&path=...&alpn=h3&mode=auto`
- **VMess**：`vmess://base64encoded...`（AEAD，`aid=0`）
- **Trojan**：`trojan://password@server:port?sni=...&type=ws&...`
- **SOCKS5**：`socks5://user:pass@server:port` 或 `socks://user:pass@server:port`

转换器支持 TCP、WebSocket、gRPC、xHTTP 和 HTTPUpgrade 传输，以及 TLS / Reality。
原 sing-box 版本中的 TUIC、Hysteria2、AnyTLS 链接需要更换为上述受支持的节点。

### 配置 xHTTP-H3 自签证书节点

在仓库 **Settings → Secrets and variables → Actions → Secrets** 中设置：

1. `NODE_LINK`：粘贴在 v2rayN 中可用的完整 `vless://` 链接，保留 `type=xhttp`、`security=tls`、`sni`、`alpn=h3`、`path` 和 `mode` 参数。
2. `NODE_CERT_SHA256`：粘贴 v2rayN 节点设置中的证书 SHA-256 指纹，例如 32 组以冒号分隔的十六进制字节，也支持去掉冒号的 64 位十六进制。若分享链接已包含 `pcs` 或 `pinnedPeerCertSha256`，此项可留空；Secret 中的值优先。
3. 在 **Actions → Auto-login-Lunes → Run workflow** 手动运行一次，确认日志中出现“Xray 代理可用”。

证书指纹会写入 Xray 的 `pinnedPeerCertSha256`。`fp=chrome` 是 TLS 客户端指纹，证书指纹请填写到 `NODE_CERT_SHA256`。带 `allowInsecure=1` / `insecure=1` 的 TLS 链接需要提供证书指纹；使用公开 CA 签发的有效证书时可省略证书指纹。服务端重新生成自签证书后，需要同步更新此 Secret。

工作流继续使用 Windows runner，默认固定下载官方 Xray `v26.12.22` 的 Windows x64 版本。转换器已适配新版出站的扁平 `settings` 格式，不再生成旧的 `vnext` / `servers` 嵌套结构。

仓库 **Variables** 中的 `XRAY_VERSION` 留空即可使用默认版本；也可设为其他官方已发布且包含 `Xray-windows-64.zip` 的版本号，或主动设为 `latest` 跟随最新发布。若之前设置了不存在的版本或 `latest`，建议删除此变量或改为 `v26.12.22`，避免自动升级带来的配置兼容问题。

初始化会先生成和校验配置，再通过本地 HTTP 代理实际请求外网；配置了 `NODE_LINK` 后，代理初始化失败会停止登录步骤。未配置 `NODE_LINK` 时使用直连。运行结束自动清理 Xray 进程和 `.xray` 临时目录。

### 注意事项
- 尽量添加一个干净的节点，以免过不了cf盾
