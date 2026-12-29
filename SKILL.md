---
name: logis
description: Use when a user requests Logix 智能仿真系统 MCP 接入、云效 MCP 与工作项提交、Logix Keygen 授权码查询或签发、学校试用申请、未发放记录、单位内网授权服务器（公司、学校等）、Relay 浮动席位、已有池证书制包、node-locking 客户绑定包、Relay Manager 内网 HTTPS 配置与健康检查排障、已有在线授权转离线、单机 .lic 签出与重签、文件加密核查、RustFS 上传或下载地址补登。
---

# Logis 技能包

根据用户的任务读取并使用对应子技能。

- 将外部 AI 客户端接入 Logix 智能仿真系统 MCP，或排查其连接与授权：[`logix-mcp-setup/SKILL.md`](logix-mcp-setup/SKILL.md)。
- 云效 MCP 接入、提交 Bug 或需求：[`aliyun-yunxiao-mcp/SKILL.md`](aliyun-yunxiao-mcp/SKILL.md)。
- 内网授权服务器、Relay 浮动席位、服务器指纹与 node-locking、已有证书制包、换机、安装包上传 RustFS、Caddy 根证书和 Logix 单位授权服务健康检查失败，优先使用 [Relay 服务器交付](logix-relay-license-issuance/SKILL.md)。服务器 MACHINE FILE、池内 LICENSE FILE 和客户 ZIP 都走该流程。已有材料只制包时不重新签发。
- 新发在线码、按校分组、处理试用审批单或登记表中的新申请，使用 [在线授权签发](logix-online-license-issuance/SKILL.md)。
- 已有在线授权转离线、签发或重签单机 `.lic`、检查文件是否加密、按校归档、上传证书、补登或刷新下载地址，使用 [离线证书签发](logix-machine-license-issuance/SKILL.md)。从原证签出时不新发在线码。
- 只问“授权码对应哪张证书”时，仅按离线技能的只读查验步骤核实归属。禁止回显原码、激活设备或签出文件。

仅说“有新申请，处理下”时先只读核对登记表。按申请区分在线码、单机离线文件和内网 Relay，无法判断时先问用户。各流程都要在签发前展示本批对象、有效期、完整权益和操作范围，等待用户明确确认最终预览。批量逐台签发适用单机流程，多设备预绑定到一份文件另行处理。

子技能的具体步骤和权限要求以各自的 `SKILL.md` 为准。
