# AI Code Review 报告

## 报告信息

| 字段 | 内容 |
| --- | --- |
| 审查快照ID | 7256b6f3-2641-421e-ac6f-8c357030eb14 |
| 团队 | platform-informatization |
| 项目 | platform-financial-system |
| 目标类型 | mr |
| MR | https://gitlab.codemao.cn/backend/platform-informatization/finanical-system/platform-financial-system/-/merge_requests/633 |
| 分支 | ykb_oa_contract_1201 -> master |
| 版本 | 92bae25e76d7a8e49179317dddb6ab79a7319ede..8d57cb266b2e268165a62a892b2c27b74de97bc0 |
| 生成时间 | 2026-12-11T09:56:23.015909+00:00 |

## 风险摘要

- Issue 总数: 12
- P0: 1
- P1: 8
- P2: 3
- P3: 0

## 重点问题汇总表

| Issue | 优先级 | 问题描述 | 问题分类 | 审查状态 | 文件 | 详情跳转 |
| --- | --- | --- | --- | --- | --- | --- |
| Issue-1 | P0 | 收款账户查询失败时记录易快报访问令牌 | general | open | platform-financial-service/src/main/java/cn/codemao/service/platform/financial/audit/ykb/runtime/AuditOrchestrator.java:1821 | [Issue-1](#issue-1) |
| Issue-2 | P1 | 附件技术失败被固化为二审成功 | general | open | platform-financial-service/src/main/java/cn/codemao/service/platform/financial/audit/ykb/runtime/AuditOrchestrator.java:401 | [Issue-2](#issue-2) |
| Issue-3 | P1 | 新增复核列是现有合同接口和任务的发布前置条件 | general | open | platform-financial-service/src/main/java/cn/codemao/service/platform/financial/domain/entity/PactContractAuditRecord.java:64 | [Issue-3](#issue-3) |
| Issue-4 | P1 | 合同复核缺少重新提交条件 | general | open | platform-financial-service/src/main/java/cn/codemao/service/platform/financial/facade/ContractAuditWorkflowFacade.java:674 | [Issue-4](#issue-4) |
| Issue-5 | P1 | 长文本 PDF 仍会截断后一次发送 | general | open | platform-financial-service/src/main/java/cn/codemao/service/platform/financial/service/ContractAiParseService.java:84 | [Issue-5](#issue-5) |
| Issue-6 | P1 | 无合同采购附件的审批编号未与单据申请号核对 | general | open | platform-financial-service/src/main/java/cn/codemao/service/platform/financial/service/PrepaymentContractService.java:155 | [Issue-6](#issue-6) |
| Issue-7 | P1 | 790 行新服务引入第二套模型分批机制 | general | open | platform-financial-service/src/main/java/cn/codemao/service/platform/financial/service/PrepaymentContractService.java:615 | [Issue-7](#issue-7) |
| Issue-8 | P1 | 台账缺失已付金额时按零元推断付款期次 | general | open | platform-financial-service/src/main/java/cn/codemao/service/platform/financial/service/YiKuaiBaoService.java:136 | [Issue-8](#issue-8) |
| Issue-9 | P1 | 既有环境变量失去对审核身份和模板的控制 | general | open | platform-financial-service/src/main/resources/application.yaml:190 | [Issue-9](#issue-9) |
| Issue-10 | P2 | 审核汇总表下载接受明文 HTTP 签名地址 | general | open | platform-financial-service/src/main/java/cn/codemao/service/platform/financial/audit/ykb/report/AuditReportDownloadService.java:93 | [Issue-10](#issue-10) |
| Issue-11 | P2 | 报告已上传后钉钉通知失败无法补发 | general | open | platform-financial-service/src/main/java/cn/codemao/service/platform/financial/audit/ykb/report/AuditReportReadyNotifier.java:47 | [Issue-11](#issue-11) |
| Issue-12 | P2 | 采购评论将外币金额展示为元 | general | open | platform-financial-service/src/main/java/cn/codemao/service/platform/financial/service/PrepaymentPurchaseRules.java:108 | [Issue-12](#issue-12) |

## Issue 详情

<a id="issue-1"></a>

### Issue-1 P0 收款账户查询失败时记录易快报访问令牌

- finding_key: `4b03e78a55675a08`
- rule_id: `SEC-001`
- category: `general`
- location: `platform-financial-service/src/main/java/cn/codemao/service/platform/financial/audit/ykb/runtime/AuditOrchestrator.java:1821`
- status: `open`

**证据**

新增 WARN 记录完整异常。queryPayeeInfos 将 accessToken 放在查询参数，Feign 10.7.4 将完整请求 URL 放进非 2xx 异常消息，HttpRetryPolicy 原样抛出。

**影响**

访问令牌进入应用日志及可能的集中日志存储。

**建议**

仅记录异常类型、HTTP 状态和内部追踪 ID，用合成令牌覆盖非 2xx 日志回归。

<a id="issue-2"></a>

### Issue-2 P1 附件技术失败被固化为二审成功

- finding_key: `5cc39e0e7e153bd1`
- rule_id: `STATE-001`
- category: `general`
- location: `platform-financial-service/src/main/java/cn/codemao/service/platform/financial/audit/ykb/runtime/AuditOrchestrator.java:401`
- status: `open`

**证据**

下载和模型异常被转换为附件 FAILED，编排器仍保存证据、发送评论并允许轮次进入 SUCCEEDED。重入按已有证据跳过识别。

**影响**

临时故障留下空白或不完整的评论，依赖恢复后也不会补齐。

**建议**

按文件保留可重试状态、成功结果及评论进度，重试耗尽后转人工。

<a id="issue-3"></a>

### Issue-3 P1 新增复核列是现有合同接口和任务的发布前置条件

- finding_key: `47f52baf6f3bbd53`
- rule_id: `DB-001`
- category: `general`
- location: `platform-financial-service/src/main/java/cn/codemao/service/platform/financial/domain/entity/PactContractAuditRecord.java:64`
- status: `open`

**证据**

revision_state 参与 BaseMapper 默认实体查询，并由复核流程显式写入。目标提交中无对应 DDL。

**影响**

目标库缺列时，存量合同查询和定时解析也会失败。

**建议**

先交付并核验 mysql8 向后兼容迁移，再让新实例接流。

<a id="issue-4"></a>

### Issue-4 P1 合同复核缺少重新提交条件

- finding_key: `ca20fb2affbbb274`
- rule_id: `SPEC-001`
- category: `general`
- location: `platform-financial-service/src/main/java/cn/codemao/service/platform/financial/facade/ContractAuditWorkflowFacade.java:674`
- status: `open`

**证据**

提交 03af717b 写明“财务节点审批后, 重新提交再评论”。扫描和发送均检查当前财务任务是否 RUNNING，触发条件没有读取重新提交事件。

**影响**

首次财务审批期间新增附件即可提前触发复核，财务已处理而新提交尚未回到财务时会跳过。

**建议**

从审批历史确定财务处理与重新提交的轮次，以轮次和附件 ID 记录复核及发送进度。

<a id="issue-5"></a>

### Issue-5 P1 长文本 PDF 仍会截断后一次发送

- finding_key: `217209505a46cf9d`
- rule_id: `SPEC-002`
- category: `general`
- location: `platform-financial-service/src/main/java/cn/codemao/service/platform/financial/service/ContractAiParseService.java:84`
- status: `open`

**证据**

提交 0142da28 写明“模型请求太长, pdf分次拆分”。文本提取器最多读取前 50 页并截断到 120000 字符，TEXT 分支仍单次调用模型。

**影响**

边界外的金额、付款条款和签署信息无法进入提取结果，部分文档仍可返回正常结果。

**建议**

按页和请求预算切分文本，合并各批结果并显式报告未处理页。

<a id="issue-6"></a>

### Issue-6 P1 无合同采购附件的审批编号未与单据申请号核对

- finding_key: `8cbe714230829b6d`
- rule_id: `FIN-002`
- category: `general`
- location: `platform-financial-service/src/main/java/cn/codemao/service/platform/financial/service/PrepaymentContractService.java:155`
- status: `open`

**证据**

表单申请号仅被转换为布尔值。附件识别出的 approvalNumber 直接用于评论，两者没有进行比较。

**影响**

误附其他采购申请时，二审可能将其展示为当前单据的付款依据。

**建议**

按完整编号匹配表单与附件，保留前导零，无法唯一匹配时标记待确认。

<a id="issue-7"></a>

### Issue-7 P1 790 行新服务引入第二套模型分批机制

- finding_key: `fbe416d3d0422b07`
- rule_id: `STRUCT-002`
- category: `general`
- location: `platform-financial-service/src/main/java/cn/codemao/service/platform/financial/service/PrepaymentContractService.java:615`
- status: `open`

**证据**

ImageBatch 按原图字节和页数分批，OA 的 ContractAiParseService 另有实际请求预算和 HTTP 413 重试。新服务还同时承担下载、识别、账期判断和评论组装。

**影响**

同类 PDF 遭遇模型请求超限时，两条合同链路的恢复行为不同，后续边界调整需要同步维护。

**建议**

共用基于实际请求大小的分批与重试机制，将跨批合并留在各用例，并独立表达账期核对结果。

<a id="issue-8"></a>

### Issue-8 P1 台账缺失已付金额时按零元推断付款期次

- finding_key: `8c676ba50826d428`
- rule_id: `FIN-001`
- category: `general`
- location: `platform-financial-service/src/main/java/cn/codemao/service/platform/financial/service/YiKuaiBaoService.java:136`
- status: `open`

**证据**

缺失或为 null 的完成支付统计被补成 0.00 和合同币种，随后可通过台账完整性检查，并按零元已付推断首期。

**影响**

已支付过首期的合同可能得到错误的付款一致性结论。

**建议**

保留缺失状态，仅使用明确返回的零值，统计不完整时跳过期次推断。

<a id="issue-9"></a>

### Issue-9 P1 既有环境变量失去对审核身份和模板的控制

- finding_key: `5c74bd7c48b3a788`
- rule_id: `CFG-001`
- category: `general`
- location: `platform-financial-service/src/main/resources/application.yaml:190`
- status: `open`

**证据**

共享 YAML 用固定 ID 替代原企业、账号和模板环境变量，且移除日常与差旅全电子模板的独立绑定。

**影响**

沿用旧环境变量且未另配 Apollo 的部署可能拒收回调、漏审模板或以错误身份请求审批。

**建议**

保留既有环境变量映射和模板入口，按环境显式配置企业、账号和模板。

<a id="issue-10"></a>

### Issue-10 P2 审核汇总表下载接受明文 HTTP 签名地址

- finding_key: `2857e4c3e908b4e8`
- rule_id: `SEC-002`
- category: `general`
- location: `platform-financial-service/src/main/java/cn/codemao/service/platform/financial/audit/ykb/report/AuditReportDownloadService.java:93`
- status: `open`

**证据**

签名地址允许 HTTP 并被直接用于下载，上传侧仅使用单字节 XOR。

**影响**

签发 HTTP 地址时，下载凭证和文件传输缺少 TLS 保护。

**建议**

仅接受 HTTPS 和许可域名，禁用自动重定向或逐跳校验。

<a id="issue-11"></a>

### Issue-11 P2 报告已上传后钉钉通知失败无法补发

- finding_key: `5a9a0720b39c7586`
- rule_id: `STATE-002`
- category: `general`
- location: `platform-financial-service/src/main/java/cn/codemao/service/platform/financial/audit/ykb/report/AuditReportReadyNotifier.java:47`
- status: `open`

**证据**

报告先持久化为 UPLOADED 后发通知。异常只记 WARN，二审重入时按已上传状态跳过通知所在分支。

**影响**

报告已经可下载，收件人仍可能永久漏收就绪通知。

**建议**

按报告轮次持久化通知进度，独立重试待发通知并保存成功回执。

<a id="issue-12"></a>

### Issue-12 P2 采购评论将外币金额展示为元

- finding_key: `f03004ce3c2cf7c9`
- rule_id: `FIN-003`
- category: `general`
- location: `platform-financial-service/src/main/java/cn/codemao/service/platform/financial/service/PrepaymentPurchaseRules.java:108`
- status: `open`

**证据**

Schema 和合并结果均保留币种，评论渲染忽略币种并固定标注元。

**影响**

非 CNY 金额或币种未知的金额会以确定的人民币单位展示。

**建议**

按已验证币种渲染金额，缺失或冲突时标记待确认。

## 剩余盲点

- 数据库 MCP 离线，未验证目标库实际表结构（尤其 revision_state 列）
- 未提供外部 TAPD/PRD 文档，Spec 对齐基于 MR 标题与 Commit 说明推断
- 未对 Apollo 运行态配置、易快报与七牛云第三方实际响应进行运行态验证
