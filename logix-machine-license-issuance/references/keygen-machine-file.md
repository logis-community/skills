# Keygen MACHINE FILE 操作细节

以下请求形状来自本工作区 Keygen CE 1.7.2 与 Logix 客户端的实际签出和解析流程。每次执行前核对部署版本、policy 和产品配置；示例不包含可用凭据或固定资源 ID。

## 先核实导入兼容性

[Keygen 离线算法](https://keygen.sh/docs/api/cryptography/)区分签名明文 `base64+ed25519` 和加密签名 `aes-256-gcm+ed25519`。Logix 4.1.4-21 单机导入在 `src-tauri/src/keygenfile.rs` 只接受前者，不能仅切换服务端参数就交付加密文件。可按目标版本的 `docs/licensing-delivery-ops.md`、`src-tauri/src/device_fingerprint/format.rs` 和实际导入逻辑复核绑定、期限和算法。尚未核实能够导入、用户要求文件加密或未接受明文时，不执行下述明文签出。

## 可复用的 v1 新签 CLI

仅在部署工具支持全部确认参数和下述校验时使用。当前 `issue_machine_license.py` 只适用于新建 v1 授权。请求文件权限为 `0600`，显式提供 `name`、`fingerprint`、`metadata`、`product_name`、`policy_name`、`policy_duration_seconds`、`license_term_months`、`checkout_ttl_seconds`、`max_file_bytes` 和 `entitlement_codes`。无 metadata 用 `{}`，策略时长可为 `null`，权益清单可为空。Owner、Group 或额度覆盖等参数无法表达时改用受控 API。

先运行 `preview`，把脱敏结果和 `approval_digest` 纳入主流程预览，补齐明文风险和交付范围。用户确认后才用同一请求文件、输出路径和摘要执行 `issue --approve-preview <approval_digest>`。签发前实时重查，摘要或状态变化即停。要求 CLI 完整请求并核验下文 v1 的四项 include、可信账户公钥签名和落盘快照。台账和发送仍按主流程处理。

## API 与凭据

- API 基础路径：`/v1/accounts/{account-id}`。仅通过既有认证机制使用必要权限。若为本次操作签发了短时管理员令牌，结束时撤销。受控进程内过滤响应及错误。密码、令牌、原码、指纹、组件摘要、证书不得进入模型上下文、普通日志、仓库或结果正文。个人记录只在必要且已授权的范围内使用。实例存在但凭据或所需权限不可用时停止并报告缺少的访问能力，不切换到其他环境。请求超时后先查询服务端是否已创建，不盲目重发写请求。
- 查询 policies、licenses、machines 时遍历分页。用目标 product 和 policy 的真实 ID，不从名称猜 ID；校验 policy 的 `maxMachines: 1`、产品关系及订阅 `duration`。
- CE 1.7.2 的许可证创建接口支持 `data.attributes.metadata`（键值对象）及部分额度覆盖字段，例如 `maxCores`、`maxUses`；`data.relationships.owner`、`group` 需要已存在的资源 ID。该版本的 `permissions` 属性在 EE 条件分支内，不作为 CE 可选授权。`entitlements` **不是** `POST /licenses` 的 attributes 或 relationships 输入；它是独立资源，通过 policy 继承或单独关联到 license。别把 `include` 误认为授权开关：它只决定签出快照包含什么。依据：[CE 1.7.2 licenses controller](https://github.com/keygen-sh/keygen-api/blob/v1.7.2/app/controllers/api/v1/licenses_controller.rb)、[machine checkout service](https://github.com/keygen-sh/keygen-api/blob/v1.7.2/app/services/machine_checkout_service.rb)。在其他版本或部署中先核对实际接口与客户端解析能力，再承诺可签发字段。
- 签发前只读列出目标 policy 的 entitlements、相关 license 的有效 entitlements 及已存在的 entitlement 资源，遍历分页并核对 ID、`code`、`name`、`metadata`。policy 授权会自动传给其 license；`GET /licenses/{id}/entitlements` 返回 policy 继承项和 license 专属项的合并结果。用户要求“无 entitlements”而 policy 已继承非空项时，不可能靠省略请求或 checkout 的 include 达成；先澄清或选择经确认的其他 policy。不要为单个用户的键值去修改共享 entitlement 的 `metadata`；每证个性化键值用确认过的 license `metadata`。依据：[entitlements API](https://keygen.sh/docs/api/entitlements/)、[licenses API](https://keygen.sh/docs/api/licenses/)。

## 已有授权的查验

- 对本部署的 `ED25519_SIGN` 授权码，以可信账户公钥验证分隔点前的原始 ASCII 字节（含 `key/` 前缀），签名按 Base64URL 解码。仅在受控环境处理原码。按已核实的 ID 用 `GET /licenses/{id}` 核对当前记录、产品、策略和原码一致性。其他格式按实际部署核验。找不到唯一匹配时停止，不用激活或试签来查证。
- 通过 `GET /licenses/{id}/machines` 查全关联，逐项核对 machine 和父证 ID。v2 再分页读取 `GET /machines/{id}/components`，检查每项所属 machine、类别、完整摘要和唯一性。在线 machine 的定位号可能由客户端按 license 生成，与客户端本地登记号不同。保留服务端实际绑定，不手工推算、替换或拼接。
- 复用已有 license 时跳过新建和改期。已有目标 machine 时也跳过激活。只有原条款与本次确认一致才进入签出，权益差异另行核对。

## 新建父许可证及经批准的补权益

- 仅新建父许可证时使用 `POST /licenses`。

  ```json
  {
    "data": {
      "type": "licenses",
      "attributes": { "name": "<用户名>" },
      "relationships": {
        "policy": { "data": { "type": "policies", "id": "<已核对的policy-id>" } }
      }
    }
  }
  ```

  仅在用户已逐项确认后，才在 `attributes` 增加确认过的 `metadata` 对象或支持的额度覆盖字段，或在 `relationships` 增加已核对的 owner/group ID；确认“无”就不传这些可选项。不要传 `entitlements` 字段。`POST /licenses` 后读取 `attributes.created`、`expiry`、`name`、`metadata`、已确认的可选属性和 policy 关系；Keygen 会将 metadata 键序列化为 lower camel case，按 API 回读后的实际键和值复核，避免拼写转换导致误发。当前“订阅版 · 1 年”policy 的 `duration` 是 `31536000`，但 CE 1.7.2 签出的实际 `expiry` 可能比创建后完整日历年略早。仅当本次新建许可证已确认完整一年且允许校正到期日时，通过 `PATCH /licenses/{id}` 将 `expiry` 设为 `created` 的下一日历年同一时刻，并从 API 回读确认；若用户确认了其他期限，则按该期限设置并回读核验。不要把 policy 的 `duration` 当作许可证有效期证明。
- `entitlements` 需先按用户确认的 code 查到准确资源 ID。若资源不存在，先核对创建账户级 entitlement 的授权及其 `name`、`code`、`metadata`，不能默默新建或改写已有资源。policy 继承项无需重复关联；license 专属项在创建 license 后、checkout 前以 `POST /licenses/{license-id}/entitlements` 关联（需 `license.entitlements.attach` 权限）。更新既有 license 时，先读取完整有效集合，只关联确实缺少的项；不要对已有集合盲目重复提交：

  ```json
  { "data": [{ "type": "entitlements", "id": "<已核对的entitlement-id>" }] }
  ```

  完整路径在 `/v1/accounts/{account-id}` 下。关联后用 `GET /licenses/{license-id}/entitlements` 遍历全部页，按 ID、code、`metadata` 核对有效集合与确认结果完全相等；额外项或缺项都应停止。接口形状见 [CE 1.7.2 entitlement relationship controller](https://github.com/keygen-sh/keygen-api/blob/v1.7.2/app/controllers/api/v1/licenses/relationships/entitlements_controller.rb)。

## 激活与签出

1. 仅在已批准首次绑定时，按部署允许的认证方式调用 `POST /machines`。设置 `data.type=machines`、`relationships.license.data` 的类型及父证 ID。v1 的 `attributes.fingerprint` 用原指纹。v2 用完整登记行第二项的 `LGX-` 登记号，在同一请求的 `relationships.components.data` 数组逐项传入 `{"type":"components","attributes":{"name":"<类别>","fingerprint":"v2:<类别>:<摘要>"}}`。回读关联和全部组件。若发现设备已存在，先查明归属，不重复创建。
2. 仅在主流程第 3 步已确认有效期、完整权益、明文风险和交付范围，且第 4 步逐条复查通过后调用 `POST /machines/{machine-id}/actions/check-out/`。例如已确认签出一份 24 小时的 v2 文件，且父证剩余时间充足，请求体如下。

   ```json
   {
     "meta": {
       "ttl": 86400,
       "encrypt": false,
       "include": ["license", "license.product", "license.policy", "license.entitlements", "components"]
     }
   }
   ```

3. v1 省去 `components`，其余四项均保留，即使权益为空也要显式请求。核对响应 `data.attributes.includes` 包含全部所需路径，再取 `data.attributes.certificate`。缺项时停止交付，查明是 include 还是服务端条款问题。参考 [CE 1.7.2 checkout controller](https://github.com/keygen-sh/keygen-api/blob/v1.7.2/app/controllers/api/v1/machines/actions/checkouts_controller.rb) 和 [include 列表](https://github.com/keygen-sh/keygen-api/blob/v1.7.2/app/services/machine_checkout_service.rb)。

## 文件期限

- `meta.ttl` 必须为有限正整数秒。若已确认实际有效至父证到期，用日期工具计算 `ceil((父证到期 UTC - 调用时 UTC).total_seconds())`。剩余时间非正时停止。例如整整 5 天为 432000 秒。只有大致天数时不能填写具体秒数，不得把示例 TTL 当成默认值。核对服务端实际的 `meta.issued`、`meta.ttl`、`meta.expiry` 和父证 `expiry`。授权截止取两者较早值，不得为对齐文件期限延长父证。
- 如单独指定更短的文件截止时刻，必须核实文件本身符合要求。父证永久时仍须有明确的有限文件截止时间。实际签出结果与确认期限不符时暂停交付。
- Keygen CE 1.7.2 用日历时长解释 `ttl`，不能仅靠秒数推算截止时间。明确要求完整日历年时，可在此版本以 `31556952` 秒为候选值，按实际签出时刻、闰年边界和文件截止时间复核。直接传 `31536000` 秒可能提前到期。

## 落盘后复验

1. PEM 封套是 `BEGIN/END MACHINE FILE`，原始文件不超过客户端 64 KiB 上限；封套体是 base64 JSON，`alg` 为 `base64+ed25519`。
2. 账户 Ed25519 公钥验证 `sig`，签名输入为 UTF-8 `"machine/" + enc`；`enc` 解码后的数据集含 `data`、`included` 和 `meta`。不要从证书本身取公钥作为信任锚。
3. `data.type == "machines"`，machine ID、指纹与经核实的绑定一致。`included` 中父 license 的 ID、`name`、policy 及 product 关系符合预期，状态为 `ACTIVE`，`maxMachines == 1`，期限未过。分别检查 `meta.issued`/`expiry` 和父 license 的 `expiry`。
4. v1 比对完整旧指纹。v2 对签名内每个 `type=components` 的资源检查 `relationships.machine.data.id == data.id`（右侧为主资源 machine ID）。核对组件 ID、名称、带前缀摘要、类别不重复，且与服务端已确认的 2–4 类组件完整一致。客户端要求本机至少两类摘要精确匹配，签发方仍须核实全部已绑定组件。
5. 在**已验签的**数据集内，检查父 license `attributes.metadata` 的完整键和值（含值类型）及已确认的额度覆盖等属性、owner/group 关系；从 `included` 中取所有 `type == "entitlements"` 的条目，按 ID、`attributes.code`、`name`、`metadata` 与确认的有效集合逐项比较，既不缺少也不多出。确认“无”时必须是空集合，且 API 的有效集合也为空；如果缺少应有条目、发现额外条目，或签名文件没有可复验的确认字段，不交付。`license.entitlements` 会将 policy 继承和 license 专属授权一并纳入签出数据，见 [CE 1.7.2 checkout 场景](https://github.com/keygen-sh/keygen-api/blob/v1.7.2/features/api/v1/machines/actions/checkouts.feature)。
6. 在受控进程内检查 `included` 中父证的 `attributes.key`，存在时与原授权比对，核对设备数据和可见字段是否符合确认范围。只报告是否含完整授权码、是否加密及比对结果。若算法、字段暴露范围或绑定与预览不符，隔离文件并暂停交付。不得手改签名内容。

若修改已签发证书的用户名、policy、entitlements、metadata 或其他已确认条款，签名内容不会自动更新，必须重新 checkout 并复验文件。只有服务端值相符仍不足以复用旧文件，需验证磁盘文件的签名快照也相符。改变服务端状态不会改写已分发文件中的签名状态；替换时提醒接收方弃用旧文件。台账回写只在新文件复验成功后进行。
