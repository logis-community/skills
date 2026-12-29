# Logix 单位内网授权排障（仅供运维）

先记录 Logix 实际失败阶段、脱敏错误码、版本和发生时间。区分「健康检查」「领取授权」「续租」「释放授权」。**只读排障**仅观察现状或执行下方 GET，不改证书、不重启服务，不退出重开 Logix，也不点「连接授权服务」。正常退出会尝试释放席位，已选择内网授权且保存了有效地址时，重开会自动领取并可能登记设备。仅获准实际领用后再做此测试。不要收集管理链接、授权头、设备组件、证书正文、原始日志或完整响应。

## 只读检查 HTTPS 入口

在故障终端用运行 Logix 的 Windows 用户打开 PowerShell。输入管理员核实过的**完整客户端 HTTPS 基址**，多池时保留 `/pools/<池 ID>`。勿输入管理链接、凭据或 `/v1/health` 后缀。以下命令仅发起 GET，请求不带授权头，只筛选状态行和设备网关标记。

```powershell
curl.exe -q --version
$base = (Read-Host 'Logix HTTPS base URL').Trim().TrimEnd('/')
if ($base -notmatch '^https://([a-z0-9.-]+|\[[0-9a-f:]+\])(:[0-9]+)?(/pools/[a-z0-9-]+)?$') {
    throw 'Check the HTTPS base URL and pool path'
}
curl.exe -q -sS --connect-timeout 5 --max-time 15 -D - -o NUL "$base/v1/health" |
    Select-String -Pattern '^HTTP/', '^Logix-Device-Binding:'
"curl exit code: $LASTEXITCODE"
```

正常预期是退出码 0、最终 **HTTP 200** 和 **`Logix-Device-Binding: v2`**。忽略代理建立隧道时的中间状态行。仅有 200 不能确认设备网关兼容。即使二者齐全也只说明健康检查通过。多池环境还保留公共 `/v1/health` 供管理器探测，漏掉池路径时也可能通过，但领取会失败。

## 按现象定位

| 现象 | 下一步 |
| --- | --- |
| 无法解析、拒绝连接或超时 | 核对客户端 DNS、服务端实际监听地址、HTTPS 端口、入站规则和代理策略。内置入口查 `Relay-Manager-Https` 任务。默认 `127.0.0.1` 和 `localhost` 只适用于本机，局域网须监听服务器具体内网 IPv4，不能填 `0.0.0.0`。 |
| `SEC_E_UNTRUSTED_ROOT`（`0x80090325`） | 检查实际入口提供的证书链、域名或 IP、系统时间、当前用户和整机的根信任。内置 CA 按[部署说明](deployment-guide.md)独立核对当前 `root.crt` 的 SHA-256，确认缺失且获准后才安装。单位代理交由其证书管理员核查。同机也须建立信任。 |
| Schannel 返回 `0x80092012`（`CRYPT_E_NO_REVOCATION_CHECK`） | Windows 无法执行吊销检查。该错误本身不能说明证书已吊销或缺少根证书。请证书管理员检查链中证书的吊销信息、策略和相关服务可达性。 |
| 旧 curl 提示 `unknown option` 或不支持 `--ssl-revoke-best-effort` | 核对 `curl.exe -q --version` 的版本和 TLS 后端，按上面的基本命令重测，另核对 Logix 自身结果。参数解析失败不能作为服务故障证据。 |
| 200 缺少 v2 标记、重定向、404 或 5xx | 核对当前池、完整路径、代理目标、响应头和服务状态。Logix 不跟随重定向。确认使用支持设备网关的 Manager，禁止代理伪造标记。 |
| 健康检查正常但领取失败 | 先看 Logix 的具体错误。404 查池路径，403 查代理是否保留 `Authorization` 及设备登记匹配，410 查有效席位及占用。领取和续租需放行 PUT，释放需放行 DELETE。若提示验签、权益或期限异常，核对当前池文件和签发配置。 |

## 在服务器本机对照检查

请求链路为 **HTTPS 入口 → HTTP 回环代理 `127.0.0.1:6349` → 设备网关 `127.0.0.1:17350` → Relay `127.0.0.1:16349`**。另有 `127.0.0.1:17349` 仅用于管理。禁止向局域网开放回环端口或将其填入 Logix。

```powershell
curl.exe -q -sS --noproxy 127.0.0.1 --max-time 15 -D - -o NUL http://127.0.0.1:6349/v1/health |
    Select-String -Pattern '^HTTP/', '^Logix-Device-Binding:'
```

若回环返回 200 和 v2 而终端失败，重点查 HTTPS 入口、池路径、证书、代理和网络。回环也失败时查管理器「概览」、本次启动的绑定状态及内部端口。

## 用 Logix 复核

Windows 的 curl 可能使用 Schannel，当前 Logix 使用 reqwest / Rustls，启动时加载系统信任。**以实际客户端的结果判断授权是否可用。** 若 Logix 已能领取并续租，而 curl 单独报告吊销检查错误，记录差异交证书管理员核查，保留现有校验。不要跳过证书、主机名或吊销校验。

若 Logix 仍失败，核对实际启动账户、代理及显式设置的 `SSL_CERT_FILE`、`SSL_CERT_DIR` 是否影响信任来源，只回报状态。变更证书且获准实际领用后，从 Windows 系统托盘右键「退出」并重新打开 Logix，再按实际错误定位。

| 可观察的证据 | 可确认的范围 |
| --- | --- |
| 管理器「已登记」「已分配」「最后领取」 | 分别表示设备登记记录、席位占用、领取时间，均不能单独证明设备当前在线或客户端已授权。 |
| Logix 连接后显示「授权有效」「本次租约截止」，授权来源为「单位 Relay LICENSE FILE」 | 本机当前已授权。另核对「产品功能授权范围」及当前账号权限。 |
| 同一客户端持续运行，「本次租约截止」随后延长 | 已观察到续租。当前默认租期 15 分钟，约每 5 分钟续租，实际受签名授权期限限制。未观察到延长时保留待验收。 |

满额拒绝、释放再领、掉线到期回收应在获准的隔离验收中分别验证。不得用生产席位制造故障。

错误码和工具差异可查 [Microsoft 证书错误码](https://learn.microsoft.com/en-us/windows/win32/com/com-error-codes-4)、[curl 证书验证](https://curl.se/docs/sslcerts.html)和 [curl 参数手册](https://curl.se/docs/manpage.html)。
