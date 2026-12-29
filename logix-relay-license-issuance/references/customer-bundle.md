# 从核验材料生成可安装的客户绑定 ZIP

先完成[已有材料配对](existing-certificates.md)或[本批签发](../SKILL.md)。明确空池或带池、目标服务器、预期席位、单实例安排、交付版本及是否包含一键根证书工具。记录 Manager、Relay 和目标 Logix 版本，按各自对应源码核对下面的接口。

## 选用哪个池

| 起点 | 处理 |
| --- | --- |
| 已有完整、已核验的本单位池 | 核对池 ID、设备登记、席位清单及旧实例切换安排。获准停服后直接走客户绑定导出，不再次导入。 |
| 只有签出文件，要求带池 | 用全新隔离数据目录。默认走下述无明文参数方式。若获准使用 Manager 界面导入，按[主流程](../SKILL.md)确认其底层参数风险。 |
| 明确要求空池 | 跳过数据库导入，不含池快照。写明可用席位为 0、补导责任人和安全交接方式。 |

Windows x64 制包机准备经审核的 Manager 程序目录、配套 Node、Caddy 与许可文件、固定提交的干净 Relay 源码、Git、Go 和 CGO 编译器。产品仓中的候选目录为 `apps/relay-manager/runtime/keygen-relay`。核对实际完整提交和工具链，不能把下方参考版本直接当作本批审批。离线时先核对本地依赖缓存。不自动接入新服务或改用未经审核的二进制。

## 禁止命令行传码时的隔离导入

这是基于产品源码的实现指引。技能不附带导入程序，Relay CLI 的 `add --key` 及调用它的界面均不能满足此限制。先核对授权方已有的受审工具是否匹配所选源码版本、使用标准输入且不会记录原始错误。无可用工具时，按以下接口在获准开发的范围内实现并用虚构数据验收，或由交付方提供经审核的导入工具。此前只能核验材料，不手工拼库，不降级为空池。

1. **先核准数据操作。** 使用本机非同步的全新私有目录，核对 Windows ACL、实际路径及所有父级，拒绝重解析点、已有文件、生产目录和路径歧义。向用户列明新建库位置、对象、迁移影响和席位数，取得对应授权。不要拿旧库作模板。
2. **核对实际迁移。** 以 Manager 文档引用的 Keygen Relay 提交 `e526121`（版本 `1.3.0-beta.1`）为例，`db/migrations` 含 18 个上行迁移，涉及 `schema_migrations`、`licenses`、`nodes`、`pools`、`audit_logs`、`event_types`、`entity_types`，含空表重建。换版本重新核对。`db.Connect` 自动执行迁移，必须在首次调用前获准。
3. **先配置空目录。** 使用授权方程序目录，不采用其他客户的运行组件或数据。 在受控进程内按 `apps/relay-manager/src/manager.ts` 构造 `new RelayManager(managerRoot, privateData)`，调用并等待 `initialize()` 和 `configure({ publicKey, approvedSeats })`。`privateData` 仅供本次制包使用。不要启动 Manager HTTP、Relay 或 Caddy，不要打开默认用户数据目录。
4. **使用同一版 Relay 的导入器。** 可用 `go build -overlay` 把受审的临时入口映射到该 Go 模块内，复用 `internal` 包，保持原源码和依赖清单不变。配对进程用独占管道向子进程标准输入逐份传递必要字段，限制条数和文件范围。禁止命令跟踪、原始错误转发和持久化输入。凭据只进入受控内存和产品所需的受限数据文件。
5. **独占新建并逐份导入。** 仅在 `privateData` 下以排他创建方式保留 `relay.sqlite`，存在即停。用 `config.New()`，`logger.Init(cfg.Logger, io.Discard)`，设置 `cfg.License.EnabledAudit = true` 及 `cfg.DB.DatabaseFilePath` 为该库绝对路径。用 `db.Connect(ctx, cfg.DB)` 取存储和连接，`licenses.NewManager(cfg.License, os.ReadFile, licenses.NewKeygenLicenseVerifier)` 创建导入器，`AttachStore(*store)` 后对每份池文件串行调用 `AddLicense(ctx, nil, filePath, licenseKey, publicKey)`。这里的 `nil` 对应该独立库的默认池。禁止自行写表或导入机器文件。
6. **核账后关闭。** 每步检查错误，逐份比对返回的授权标识及原件摘要。单份提交不会使整批自动回滚，任一失败都要隔离该库，按已入库记录核账，禁止盲重试。确保连接关闭、写入完成后再导出。新安装时设备登记、节点和占用均应为空。

## 客户绑定导出

使用 Manager「离线交付 → 客户绑定交付」。受控程序可调用同一 `RelayManager.exportCustomerBundle`，参数按 `src/contracts.ts` 的 `CustomerDeliveryRequest` 组装。

- `fingerprint` 用目标服务器的 64 位小写十六进制指纹，`relaySource` 用审核过的绝对路径。`authorization` 仅在受控进程中传入机器文件与配对码。
- `includePool` 按批准范围选择。带池时先停用制作快照的源实例（Relay 与代理都要停），确认交付后该源实例保持停用，再设置 `confirmSingleInstance` 为真。若制包使用独立隔离库，另有在用旧服务器，导出前须明确切换计划，运行新机安装器前必须实际停用旧机并防止自动恢复。导出会快照当前池和设备登记。不能用 `exportBundle`、本机备份或单独编译替代。
- 等待导出完成，以返回的 `path` 为唯一打包源。Manager 编译前后均执行 `verifyCustomerMachineFile`。检查产物时再次核对整批期限。不要在制包机运行客户绑定的 Relay。

## 复验实际交付的 ZIP

1. 对照[主流程的必备文件](../SKILL.md)检查导出目录。只压缩该目录的内容，保留相对路径，使 `install.cmd` 位于 ZIP 根。可用 `System.IO.Compression.ZipFile` 新建归档，输出放在目录外，禁止覆盖。安装说明、私有映射、证书原件目录、日志和临时工具不入包。
2. 检查 ZIP 条目并解压到另一个空的受限目录。拒绝绝对路径、越界、链接、重名或大小写冲突。比对解压前后的 `manifest.json` 与文件集合。格式 1 的 `files` 应恰好覆盖除清单自身外的所有普通文件，逐项复算 `sha256`，不接受多余文件或 SQLite 旁文件。独立核对绑定构建记录的 `sourceRevision`、`version`、`fingerprint`、`publicKey`、`relaySha256` 与本次输入和可执行文件。
3. 在受控进程内复验解压出的 `seed/server-authorization.json` 与 `seed/settings.json`。带池包另取已验过的 `seed/relay.sqlite` 副本只读检查，`PRAGMA integrity_check` 应为 `ok`，`PRAGMA foreign_key_check` 应无行。核对 `seed/device-bindings.json` 与预期一致。迁移包中的既有登记需按切换清单核对，不擅自清空。
4. **核对池内实际记录。** 用 `src/pool.ts` 的 `readPool` 和 `readPoolCertificate` 逐项比对 GUID、文件 SHA-256 和占用。两者读取全库，无法确认池归属或配对正确。按该版本 `db/queries/licenses.sql` 在受控只读副本中核查。Manager 按独立目录切池，网关转发到 Relay 默认池。默认池记录应为 `pool_id IS NULL`，其中 `node_id IS NULL` 才是空闲槽位。发现意外命名池记录时暂停。用库内每条记录自身的配对码在内存中复验文件和签名身份，仅返回脱敏结果。分列已核验总量、已占用量和空闲量。
5. 若要求客户端兼容复验，在获准的隔离环境用包内每份文件和配对码在内存中模拟领取响应，不请求现场席位。响应含原件字节的 Base64（`license_file`）、配对码（`license_key`）、租约截止时间戳（`expires_at`）和剩余秒数（`expires_in`）。按目标版本调用 `relay::parse_claim_response` → `keygenfile::decode_relay_license_file` → `keygenfile::verify_site_license_file_with_key` → `relay::effective_expiry`。核对产品、权益、最早期限和服务租期。当前实现限制响应总长 128 KiB，15 分钟租期需支持 900 秒的客户端，旧版可能只接受 60 秒。
6. 记录最终 ZIP 字节数、SHA-256、实际席位、最早期限、脚本版本及复验范围。检查失败不交付，妥善清理本次临时副本。离线复验不能代替目标机安装、HTTPS 连接或实际领用。后续按授权选择[私有归档](rustfs-delivery.md)和[部署验收](deployment-guide.md)。
