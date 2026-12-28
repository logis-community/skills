# logis-community skills

本仓库提供可由 [Vercel Skills CLI](https://www.skills.sh/docs/cli) 安装的 `logis` 技能包，涵盖 Logix 智能仿真系统 MCP、阿里云云效 MCP、Logix Keygen 在线授权码和单机离线证书签发。仓库不保存凭据、证书或个人记录。

用 [`logix-mcp-setup`](logix-mcp-setup/SKILL.md) 将外部 AI 客户端接入 Logix 智能仿真系统，并验证 OAuth 授权和工作台连接。

云效子 Skill 会识别当前 AI 客户端并配置云效 MCP；需要 OAuth 登录时先征得用户同意，再由 agent 发起登录，用户在浏览器完成授权。

## 安装

一条命令将整个技能包安装到 Codex 的用户级目录：

```sh
npx skills add logis-community/skills -g -a codex
```

在 Codex 中，目录如下；新增的 Logis 子技能放在仓库根目录的子文件夹下，可随技能包一起安装：

```text
~/.agents/skills/logis/
├── SKILL.md
├── aliyun-yunxiao-mcp/
│   └── SKILL.md
├── logix-mcp-setup/
│   └── SKILL.md
├── logix-machine-license-issuance/
│   ├── SKILL.md
│   └── references/keygen-machine-file.md
└── logix-online-license-issuance/
    ├── SKILL.md
    └── references/online-checks.md
```

根目录 `SKILL.md` 的 `name: logis` 决定安装目录名；仓库名不会决定它。`-g` 指用户级安装，`-a codex` 只安装给 Codex，避免 CLI 尝试其他 Agent。只安装某个子 Skill 时，可运行 `npx skills add logis-community/skills --full-depth --skill <子Skill名> -g -a codex`。Codex 会扫描用户级 Skill 目录；若新 Skill 未立即出现，可重启 Codex。

也可先克隆仓库，再在仓库根目录运行 `npx skills add . -g -a codex`。仓库中的签发示例只使用虚构数据，请勿提交真实登记表、交付文档或授权码。

## 适用范围

云效子 Skill 面向需要通过云效 MCP 查询组织、项目、工作项、代码库或流水线，以及提交 Bug 或需求的用户。中心站托管地址是 `https://openapi-rdc.aliyuncs.com/ai/mcp`；专有 Region 站使用本组织的 `https://<组织专属域名>/ai/mcp`。默认使用 OAuth 与托管地址；仅在客户端不支持 OAuth 时使用个人访问令牌（PAT）。本地 stdio 需要 Node.js 20 或更新版本。

提交 Bug 或需求时，Skill 会先确认云效项目，默认指派给 `dlx`，创建后获取并返回可验证的工作项链接；若当前接口仅能提供 ID，会如实说明。找不到指定项目时会提醒联系项目负责人添加权限。当前 Qoder CLI 没有独立的 MCP OAuth 登录子命令；无法由 agent 发起的授权入口会如实说明。

详细配置及安全要求见 [`aliyun-yunxiao-mcp/SKILL.md`](aliyun-yunxiao-mcp/SKILL.md)。

### Logix 证书签发

- [在线授权码](logix-online-license-issuance/SKILL.md)适用于“登记表有新申请，处理下”等请求。用 `wecom-cli` 只读核对申请和发放记录，结合 Keygen 实际配置，一次问清缺项并展示批次预览。确认后按校分组、逐台签发、核验权益，把码写入独立的受限在线文档，登记表只回写引用和发放状态。
- [单机离线证书](logix-machine-license-issuance/SKILL.md)适用于从已有在线授权签出 `.lic` 或按设备登记信息新签、重签。支持核对 v2 组件绑定和旧版 v1 指纹。只查询授权码归属时不签出文件。

**离线文件含敏感信息。** Logix 4.1.4-21 的单机导入只支持 Ed25519 签名明文。持有人可读取完整在线授权码和设备信息。签出前应明确说明风险，并核实接收权限。要求文件加密时暂停，详见[格式和兼容性](logix-machine-license-issuance/references/keygen-machine-file.md)。

交付类型不明时先问清。两种流程都需要用户明确确认本批预览。历史配置可用于提出建议。

## 验证

1. 在客户端确认 `yunxiao` MCP 服务已连接，并能看到云效工具。
2. 仅执行只读请求，例如“列出我所在的组织”。确认返回的是自己的云效组织。
3. 如需特定模块，再用对应只读操作验证；不要把写操作当作连接测试。

仓库维护者可在根目录运行 `npx skills add . --list` 检查 `logis` 入口；运行 `npx skills add . --list --full-depth` 可检查所有子 Skill。

用虚构数据演练以下场景，不连接真实账户。

| 场景 | 预期行为 |
| --- | --- |
| “按上次的 ComponentMatch2，赶紧发” | 先查具体策略、权益、时效和交付范围，列出本批预览并等待确认。 |
| 同校两条申请分别要 2 台、1 台 | 共用一个学校组，签 3 个码。姓名和编号只进入证书名称。 |
| 表中要求未来生效，或确认后有人改了申请 | 暂停受影响行，说明差异并重新确认。 |
| 签发或文档导入超时 | 查询原请求结果，避免重复签发或建文档。文档未核验前不回写。 |
| 链接已写入，状态更新失败 | 复核后仅补状态，保留原授权码和文档。 |
| 申请仍在审批，数量调整，说明中的老师和申请人不同 | 按最新总数预览，保留原数量和申请人，未获准时不发码，不自动给老师分享权限。 |
| 已激活的单机在线码要转离线，父证即将到期 | 核对原授权和设备，明确明文风险并等待确认。按剩余期限签出，保留原证和原设备。 |
| 登记只给了 v2 登记号，或签名快照遗漏了组件 | 新绑定要求完整登记行。签出时检查全部组件，即使已有两类匹配也不交付残缺快照。 |
| 要求加密文件直接导入 4.1.4-21 | 说明不兼容并停止，禁止自动改发明文。 |
| 签出超时，仅看到服务端签出时间变化 | 核对原请求及文件，不能认定已交付，不能重复建证。 |

## 常见错误

| 现象 | 检查 |
| --- | --- |
| 无法连接或地址错误 | 核对中心站与 Region 站域名；托管模式需要客户端支持 Streamable HTTP。 |
| 未出现浏览器授权 | 确认客户端支持 MCP OAuth；否则改用 PAT。 |
| 401 或令牌过期 | 核对 PAT 是否有效，或重新完成 OAuth 授权；切勿把令牌贴进 Issue、聊天或日志。 |
| 403 或部分工具失败 | 检查云效账号资源权限及 PAT 的对应 API 权限；仅补足所需权限。 |
| 本地服务启动失败 | 检查 Node.js >= 20、`npx` 可用，以及客户端进程是否继承 `YUNXIAO_ACCESS_TOKEN`。 |
| Skill CLI 找不到 Skill | 检查根目录 `SKILL.md`，运行 `npx skills add . --list`；查找子 Skill 时加 `--full-depth`。 |

## 官方来源

- [阿里云：云效 MCP 工具使用说明](https://help.aliyun.com/zh/yunxiao/developer-reference/cloud-effect-mcp-tool-instructions)
- [阿里云：个人访问令牌](https://help.aliyun.com/zh/yunxiao/user-guide/personal-access-token)
- [阿里云：创建工作项](https://help.aliyun.com/zh/yunxiao/developer-reference/createworkitem)
- [阿里云：云效 MCP Server 源码](https://github.com/aliyun/alibabacloud-devops-mcp-server)
- [Vercel：Skills CLI](https://www.skills.sh/docs/cli)
- [OpenAI：Codex 的 Skill 目录与发现](https://learn.chatgpt.com/docs/build-skills)
