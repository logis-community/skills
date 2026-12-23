---
name: logis
description: Use when a user requests Logix 智能仿真系统 MCP 接入、云效 MCP 与工作项提交、Logix Keygen 在线证书或授权码、处理登记表中的新申请或未发放记录，或单机离线证书签发与重签。
---

# Logis 技能包

根据用户的任务读取并使用对应子技能。

- 将外部 AI 客户端接入 Logix 智能仿真系统 MCP，或排查其连接与授权：[`logix-mcp-setup/SKILL.md`](logix-mcp-setup/SKILL.md)。
- 云效 MCP 接入、提交 Bug 或需求：[`aliyun-yunxiao-mcp/SKILL.md`](aliyun-yunxiao-mcp/SKILL.md)。
- 处理 Logix 在线证书、授权码、按学校分组或登记表中的新申请，使用 [在线授权签发](logix-online-license-issuance/SKILL.md)。
- 从发放台账签发或重签 Logix 单机离线机器证书（`.lic`），使用 [离线证书签发](logix-machine-license-issuance/SKILL.md)。

仅说“有新申请，处理下”时先只读核对登记表。按申请区分在线码和离线文件，无法判断时先问用户。两种流程都要在签发前展示本批预览并取得明确确认。Relay 站点文件另行处理。

子技能的具体步骤和权限要求以各自的 `SKILL.md` 为准。
