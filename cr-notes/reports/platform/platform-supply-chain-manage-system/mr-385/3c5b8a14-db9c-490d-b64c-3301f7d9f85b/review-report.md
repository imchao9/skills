# AI Code Review 报告

## 报告信息

| 字段 | 内容 |
| --- | --- |
| 审查快照ID | 3c5b8a14-db9c-490d-b64c-3301f7d9f85b |
| 团队 | platform |
| 项目 | platform-supply-chain-manage-system |
| 目标类型 | mr |
| MR | https://gitlab.codemao.cn/backend/platform-informatization/supply-chain/platform-supply-chain-manage-system/-/merge_requests/385 |
| 分支 | feature/zhengzhou -> master |
| 版本 | b86a5986467fbb11243baa8b13d3304bce655188..fd14994783a11c419f13a6dd5cc4522ffa28518a |
| 生成时间 | 2026-12-08T08:35:09.385524+00:00 |

## 风险摘要

- Issue 总数: 21
- P0: 9
- P1: 10
- P2: 2
- P3: 0

## 重点问题汇总表

| Issue | 优先级 | 问题描述 | 问题分类 | 审查状态 | 文件 | 详情跳转 |
| --- | --- | --- | --- | --- | --- | --- |
| Issue-1 | P0 | 仓库基线缺少分仓新表与新列 DDL，常规旧单查询也会失败 | sql_schema | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/resources/db/mysql/mapper/FreightWaybillLogisticsTrackMapper.xml:48 | [Issue-1](#issue-1) |
| Issue-2 | P0 | 已取消的出库单在并发同步下仍会被扣减库存 | concurrency | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/facade/impl/BusinessBillFlowFacadeImpl.java:556 | [Issue-2](#issue-2) |
| Issue-3 | P0 | 库存不足未扣齐时仍被视为已入账并可触发整单完成通知 | spec_correctness | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/facade/impl/BusinessBillFlowFacadeImpl.java:612 | [Issue-3](#issue-3) |
| Issue-4 | P0 | 缺少采购明细时已扣减库存的分仓流水可被旧重跑二次扣减 | business_logic | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/facade/impl/BusinessBillFlowFacadeImpl.java:1347 | [Issue-4](#issue-4) |
| Issue-5 | P0 | 分仓补扣通过 REQUIRES_NEW 先提交库存，流水修复与异常状态不在同一事务 | transaction | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/impl/DepartmentStockRetryServiceImpl.java:294 | [Issue-5](#issue-5) |
| Issue-6 | P0 | 快递100 异步查询回写未校验当前快递单号，可将已换号包裹覆盖回旧号 | concurrency | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/impl/FreightWaybillLogisticsTrackServiceImpl.java:712 | [Issue-6](#issue-6) |
| Issue-7 | P0 | 授权配置 JSON 解析失败时异常链可能将明文凭据打入日志 | security | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/jushuitan/api/JushuitanNewApiManager.java:416 | [Issue-7](#issue-7) |
| Issue-8 | P0 | 第三方分页 JSON 数组出现 null 元素时直接触发 NPE 打断整批同步 | nullability | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/jushuitan/api/JushuitanShippingResponseParser.java:20 | [Issue-8](#issue-8) |
| Issue-9 | P0 | 完成通知检查在循环中重复查询子单与流水（4 × 出库单数次 SQL） | sql_performance | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/ShunyiShipmentCompletionService.java:83 | [Issue-9](#issue-9) |
| Issue-10 | P1 | 售后换号复制分仓标记与包裹出库引用但未迁移子单/出库关系 | compatibility | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/facade/impl/WaybillFacadeImpl.java:1859 | [Issue-10](#issue-10) |
| Issue-11 | P1 | 同 SKU 属于多个借用部门时合法出库被永久拒绝入账 | business_logic | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/facade/impl/BusinessBillFlowFacadeImpl.java:695 | [Issue-11](#issue-11) |
| Issue-12 | P1 | 多包裹换号或包裹消失时历史快递号残留并参与齐套判断 | business_logic | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/ShunyiSplitShipmentService.java:686 | [Issue-12](#issue-12) |
| Issue-13 | P1 | 推仓后无条件切入新链路且独立库存看板被强绑默认空限频组 | compatibility | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/impl/FreightWaybillSyncServiceImpl.java:1212 | [Issue-13](#issue-13) |
| Issue-14 | P1 | 完成通知先发后标存在并发重复投递，且主包裹换号重发与技术方案口径冲突 | mq_reliability | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/ShunyiShipmentCompletionService.java:141 | [Issue-14](#issue-14) |
| Issue-15 | P1 | 历史单/非顺一多运单 RPC 字段从拼接多值退化为单值，且未核对即改写原始 JSON RPC | compatibility | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/impl/FreightWaybillServiceImpl.java:3500 | [Issue-15](#issue-15) |
| Issue-16 | P1 | 部分发货期间即向 CRM 推送主包裹轨迹，与技术方案约定相反 | spec_correctness | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/impl/FreightWaybillLogisticsTrackServiceImpl.java:725 | [Issue-16](#issue-16) |
| Issue-17 | P1 | orderHasLogistics 对分仓单仅查主包裹，副包裹先有轨迹时误返回 false | spec_correctness | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/controller/rpc/WaybillClientController.java:277 | [Issue-17](#issue-17) |
| Issue-18 | P1 | 人工按时间窗补查共享 5 秒总预算与 600ms 限频间隔冲突，10 页必超时 | performance | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/jushuitan/api/JushuitanNewApiManager.java:383 | [Issue-18](#issue-18) |
| Issue-19 | P1 | 出库时间窗补查缺少持久化水位，单次失败或停调超 5 分钟将漏掉已通知主单的后续换号 | business_logic | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/job/SyncShunyiSplitShipmentJob.java:73 | [Issue-19](#issue-19) |
| Issue-20 | P2 | 混合单号人工补查中，新单失败会立即抛错并跳过同批历史单 | business_logic | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/facade/impl/WaybillFacadeImpl.java:333 | [Issue-20](#issue-20) |
| Issue-21 | P2 | 新增 927 行核心巨类且持续扩大 8 个千行旧文件，分仓分支散落 6 个层级 | maintainability | open | platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/ShunyiSplitShipmentService.java:67 | [Issue-21](#issue-21) |

## Issue 详情

<a id="issue-1"></a>

### Issue-1 P0 仓库基线缺少分仓新表与新列 DDL，常规旧单查询也会失败

- finding_key: `248921f35b424971`
- rule_id: `SQL-001`
- category: `sql_schema`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/resources/db/mysql/mapper/FreightWaybillLogisticsTrackMapper.xml:48`
- status: `open`

**证据**

FreightWaybillLogisticsTrackMapper.xml:48-82 无条件查询 jst_outbound_id 和 trace_order；FreightWaybill 新增持久化列 jst_children_status（影响所有 MyBatis-Plus 默认投影）；StockOutExceptionLog:33 新增 source_business_bill_flow_id（现有 DDL 仅建在扣减过程表）；MR 无任何 SQL 迁移，且缺少 4 张 tbl_freight_waybill_jst_* 表定义。

**影响**

若生产/测试环境未提前单独执行完整 DDL（含索引、默认值与唯一键），上线后旧单物流查询和主单读取都会直接报缺列/缺表故障。

**建议**

补齐前向兼容 DDL 迁移脚本（含主单 jst_children_status 默认 0、轨迹新列可空、子单/出库/明细唯一键及 tbl_stock_out_exception_log.source_business_bill_flow_id），应用发布前必须先执行并回读核验。

<a id="issue-2"></a>

### Issue-2 P0 已取消的出库单在并发同步下仍会被扣减库存

- finding_key: `c66ead918ac96a05`
- rule_id: `CONC-001`
- category: `concurrency`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/facade/impl/BusinessBillFlowFacadeImpl.java:556`
- status: `open`

**证据**

ShunyiSplitShipmentService:483-498 先在锁外用快照筛出 CONFIRMED 出库，再调用 postJstOutbound(id)；若期间另一次同步或人工补查已将该出库更新为 CANCELLED（保留了原 outboundTime 和明细），BusinessBillFlowFacadeImpl:556-594 在 selectByIdForUpdate 行锁内只校验归属、已有流水和出库时间，未复核 sourceStatus == CONFIRMED。

**影响**

未入账就取消的出库单仍会扣减部门库存并写入流水，后续同步发现已入账逆转也不会自动冲回，造成库存与账目失真。

**建议**

在 postJstOutbound 的行锁内必须复核 JstOutboundStatus.fromCode(outbound.getSourceStatus()) == CONFIRMED，并在同一主单并发边界内校验累计实发与状态汇总。

<a id="issue-3"></a>

### Issue-3 P0 库存不足未扣齐时仍被视为已入账并可触发整单完成通知

- finding_key: `f6ce0846db6f7368`
- rule_id: `SPEC-001`
- category: `spec_correctness`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/facade/impl/BusinessBillFlowFacadeImpl.java:612`
- status: `open`

**证据**

技术方案要求单张出库单全部物料扣减、流水与 posted 标记一起成功或失败、任一物料失败整单留待重试。实际代码 BusinessBillFlowFacadeImpl:612-639 在物料缺货时写入未扣减流水并填入 relateCode2=ioId，而 ShunyiShipmentCompletionService:107-112 / BusinessBillFlowFacadeImpl:533-537 仅以存在任意匹配流水即判定已入账。

**影响**

出库单包含 A/B 两物料且 B 缺货时，A 扣减与 A/B 流水会一起提交，B 落入异步异常重跑，而主单状态和完成通知门槛已将该出库视作完整入账并提前通知上游。

**建议**

对齐技术方案口径：若要求严格原子入账，缺货时整张出库单回滚并留待重试；若业务允许缺货先记异常流水再补扣，则 hasOutboundFlow 必须校验该出库单所有实发明细均已扣减完成（无未处理缺货异常/空库存部门流水），且明确与产品/技术方案对齐。

<a id="issue-4"></a>

### Issue-4 P0 缺少采购明细时已扣减库存的分仓流水可被旧重跑二次扣减

- finding_key: `15622c1dd8d2f088`
- rule_id: `LOGIC-001`
- category: `business_logic`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/facade/impl/BusinessBillFlowFacadeImpl.java:1347`
- status: `open`

**证据**

BusinessBillFlowFacadeImpl:1357 先给 flow 写入 deductTraceNo，随后 1396-1408 查不到采购明细时写入未绑定 sourceBusinessBillFlowId 的 PURCHASE_INFO_ERROR 异常且 stockDepartmentNumber 保持为空；postJstOutbound:625 只判 deductTraceNo 非空即提交。DepartmentStockRetryServiceImpl:278-289, 549-592 将无来源流水 ID 的异常路由进旧重跑路径，仅按空部门、detailItemId、materielCode 和数量匹配，未排除已有 deductTraceNo 的流水。

**影响**

当某物料在单张出库内发完且缺失采购明细时，旧重跑可命中这条已扣减流水，在库存充足时再次扣减同一数量造成重复扣库。

**建议**

将采购资料缺失路由到仅补全流水信息的修复入口，不走扣库重跑；同时所有库存补扣候选查询必须显式排除 deductTraceNo 非空的流水。

<a id="issue-5"></a>

### Issue-5 P0 分仓补扣通过 REQUIRES_NEW 先提交库存，流水修复与异常状态不在同一事务

- finding_key: `8f89f391d9eb2f0a`
- rule_id: `TX-001`
- category: `transaction`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/impl/DepartmentStockRetryServiceImpl.java:294`
- status: `open`

**证据**

DepartmentStockRetryServiceImpl:294-335, 376-398, 711-739 调用 deductActualStockForRetry -> executeDeductionLifecycle（PROPAGATION_REQUIRES_NEW 独立提交库存），返回后才逐条 updateById/save 修复流水，最后更新异常状态；已扣减但修复失败标为 SKIPPED，而重试扫描只查 PENDING/FAILED。

**影响**

库存提交后进程重启会残留 PROCESSING 状态；跨采购批次拆分流水时第二条插入失败会留下已扣库存与残缺成本流水且不会被自动重扫。

**建议**

按来源流水 ID 加锁，将库存扣减、全部流水修复与异常状态更新收敛至同一本地事务（或提供可自动恢复的补偿状态机）。

<a id="issue-6"></a>

### Issue-6 P0 快递100 异步查询回写未校验当前快递单号，可将已换号包裹覆盖回旧号

- finding_key: `252aab49e36c9086`
- rule_id: `CONC-002`
- category: `concurrency`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/impl/FreightWaybillLogisticsTrackServiceImpl.java:712`
- status: `open`

**证据**

ShunyiSplitShipmentService:692-719 换号时复用原轨迹记录 id 并重置单号、正文和状态；而并发执行中的 FreightWaybillLogisticsTrackServiceImpl:631-647, 712-732 使用查询前快照的旧 deliveryWaybillNo 写入 updateTrack，且更新条件仅有 eq(id, track.getId())，随后还可按旧号推送 CRM。

**影响**

换号成功后被在途异步任务回写为旧单号与旧轨迹（甚至标为 DONE），导致 logistics_no 与 delivery_waybill_no 错位及错误轨迹外泄。

**建议**

更新轨迹时以 id + 原 deliveryWaybillNo（或版本号）做乐观锁条件，且仅更新轨迹相关列不回写 deliveryWaybillNo；更新影响行数为 0 时跳过 CRM 推送与队列清理。

<a id="issue-7"></a>

### Issue-7 P0 授权配置 JSON 解析失败时异常链可能将明文凭据打入日志

- finding_key: `fcf8b359c440abe7`
- rule_id: `SEC-001`
- category: `security`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/jushuitan/api/JushuitanNewApiManager.java:416`
- status: `open`

**证据**

JushuitanNewApiManager:416-417 使用默认 ObjectMapper.readTree(account.getConfig()) 解析含 appSecret/accessToken 的配置字符串；Jackson 2.10 默认开启 INCLUDE_SOURCE_IN_LOCATION，异常信息含原文片段，527-540 将原异常作为 cause 包装进 JushuitanBranchException，ShunyiSplitShipmentService:241-245, 338-339 将整条异常栈写入日志。

**影响**

配置文本存在语法错误时，appSecret / accessToken 明文片段可能直接泄露至应用日志和 SLS。

**建议**

解析敏感配置时使用禁用 INCLUDE_SOURCE_IN_LOCATION 的独立 ObjectMapper/JsonFactory，并在边界吞掉原始 cause，只保留 accountId 与脱敏错误类型。

<a id="issue-8"></a>

### Issue-8 P0 第三方分页 JSON 数组出现 null 元素时直接触发 NPE 打断整批同步

- finding_key: `23f9060cbd1c8ff6`
- rule_id: `NULL-008`
- category: `nullability`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/jushuitan/api/JushuitanShippingResponseParser.java:20`
- status: `open`

**证据**

JushuitanShippingResponseParser:20-68 仅校验 orders/datas 为数组，Jackson treeToValue 遇 JSON null 返回 Java null，随后 ShunyiSplitShipmentService:179/210 直接 groupingBy(getSoId) 或访问字段；且 654/672 遍历 clusterInfos 未对 courier 判空即调 courier.getLId()。

**影响**

单条 null 元素会导致整批 20 或 50 张主单同步失败，或使整张出库单保存事务回滚。

**建议**

在 JushuitanShippingResponseParser 解码边界显式拒绝 null 元素并返回带页码/下标的结构化异常；groupingBy 前过滤/校验 key 非空；遍历 clusterInfos 判空元素。

<a id="issue-9"></a>

### Issue-9 P0 完成通知检查在循环中重复查询子单与流水（4 × 出库单数次 SQL）

- finding_key: `81146a858ffb98ee`
- rule_id: `SQL-002`
- category: `sql_performance`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/ShunyiShipmentCompletionService.java:83`
- status: `open`

**证据**

ShunyiShipmentCompletionService:83-120 在两次 stream().anyMatch(...) 中均对每张出库单调用 hasOutboundFlow(outbound)，而 192-197 每次执行 childMapper.findForOutbound (selectById) + businessBillFlowFacade.hasJstOutboundFlow (count)，健康主单触发 4 × N 次循环 SQL。

**影响**

拆单和多出库主单在定时扫描及等待取号重查阶段产生大量无谓数据库往返。

**建议**

按 waybillNo 一次性批量查询子单集合并复用 findRecordedJstOutbounds 批量获取已入账出库索引，按 jstOutboundId 预聚合包裹数。

<a id="issue-10"></a>

### Issue-10 P1 售后换号复制分仓标记与包裹出库引用但未迁移子单/出库关系

- finding_key: `f9de8e2e3babed45`
- rule_id: `COMPAT-001`
- category: `compatibility`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/facade/impl/WaybillFacadeImpl.java:1859`
- status: `open`

**证据**

WaybillFacadeImpl:1859-1925 的 handleReplaceAccountShipping 克隆主单和轨迹记录时原样保留 jstChildrenStatus 与 jstOutboundId，未迁移或映射子单与出库表，而新详情与同步均按新 waybillNo 检索。

**影响**

换号后新主单呈现“子单已查全但零子单”，后续聚水潭按原 so_id 回传的变更也只更新旧主单。

**建议**

明确仓库履约归属（原 so_id）与交易归属（新订单）映射关系，避免克隆半套分仓状态。

<a id="issue-11"></a>

### Issue-11 P1 同 SKU 属于多个借用部门时合法出库被永久拒绝入账

- finding_key: `b887f91f67e04f9e`
- rule_id: `LOGIC-002`
- category: `business_logic`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/facade/impl/BusinessBillFlowFacadeImpl.java:695`
- status: `open`

**证据**

FreightWaybillServiceImpl:1684-1712 推仓按物料汇总，但按借用部门等维度保留多条 FreightWaybillDetailItem；BusinessBillFlowFacadeImpl:695-716 的 matchJstActualItems 仅按 materielCode 查找，candidates.size() != 1 即抛 IllegalStateException。

**影响**

同发货单内含相同 SKU、不同借用部门的多行物料时，仓库正常出库但 SCM 每轮补查都报异常卡单，主单永远无法完成。

**建议**

按已冻结的分摊明细顺序与剩余待扣数量将实发量分配到各条 DetailItem，或推仓时携带可回传的明细行标识。

<a id="issue-12"></a>

### Issue-12 P1 多包裹换号或包裹消失时历史快递号残留并参与齐套判断

- finding_key: `ea72843cff4649cf`
- rule_id: `LOGIC-003`
- category: `business_logic`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/ShunyiSplitShipmentService.java:686`
- status: `open`

**证据**

ShunyiSplitShipmentService:686-747 仅在 changed.size()==1 && newNumbers.size()==1 时原地替换；若 [A,B] 变为 [C,D] 或 [A, 空号]，旧号继续保留在轨迹表，ShunyiShipmentCompletionService:113-120 按历史全部非空记录计数仍满足 knownCount >= expectedCount。

**影响**

尚未取得全部当前包裹号即可能提前触发完成通知，且主包裹 trace_order=1 仍指向已作废旧号。

**建议**

引入当前有效包裹版本/作废标记对账，完成检查仅统计当前有效版本；无法唯一对应换号时记录异常并暂缓通知。

<a id="issue-13"></a>

### Issue-13 P1 推仓后无条件切入新链路且独立库存看板被强绑默认空限频组

- finding_key: `e7660e54c258b79f`
- rule_id: `COMPAT-002`
- category: `compatibility`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/impl/FreightWaybillSyncServiceImpl.java:1212`
- status: `open`

**证据**

FreightWaybillSyncServiceImpl:1212-1251 推仓成功后绕过 JushuitanApiRouter.newApiEnabled 直接切为 PENDING 且不再初始化旧轨迹；同时 SupplyChainConfig:200 与 JushuitanNewApiManager:556-563 将限频分组默认设为空 Map，独立需求 SyncShunyiBranchStockJob 也走同一强制校验。

**影响**

上线时若有任意顺一账号未在 Apollo 配齐新版授权或 rateLimitGroupByAccountId，仓库已接单但 SCM 永久卡待查，且既有库存看板同步也会直接报错。

**建议**

建单前前置校验履约模式与新版配置（或保留账号级灰度开关）；对独立库存看板明确配置兜底与发布前 Apollo 校验清单。

<a id="issue-14"></a>

### Issue-14 P1 完成通知先发后标存在并发重复投递，且主包裹换号重发与技术方案口径冲突

- finding_key: `88acda2817cc4af1`
- rule_id: `MQ-001`
- category: `mq_reliability`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/ShunyiShipmentCompletionService.java:141`
- status: `open`

**证据**

ShunyiShipmentCompletionService:75-81, 141-178 无并发互斥锁，先发 CRM/交易/状态 3 条 MQ 后才 CAS 标记 SYNC，任一渠道失败下次三路全重发；此外 ShunyiSplitShipmentService:709-715 主包裹换号会重置已通知单为 NOT_SYNC，与技术方案 L118“通知已完成则不重复发”相反。

**影响**

同步任务与补发任务重叠或单渠道瞬断会导致上游重复收到完成消息；换号重发若上游未预期也可能引发状态覆盖。

**建议**

增加主单级互斥或按（主单、事实版本、渠道）落 outbox 表分渠道记账；并与上游确认主包裹换号后是否应重发完成通知。

<a id="issue-15"></a>

### Issue-15 P1 历史单/非顺一多运单 RPC 字段从拼接多值退化为单值，且未核对即改写原始 JSON RPC

- finding_key: `05d7ec5a71c7b5a5`
- rule_id: `COMPAT-003`
- category: `compatibility`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/impl/FreightWaybillServiceImpl.java:3500`
- status: `open`

**证据**

FreightWaybillServiceImpl:3500-3518 与 WaybillClientController:155-173 对历史单也用单条 primary 生成 deliveryWaybillNo/expressCompany/waybillStateValue（原为多轨迹拼接）；FreightWaybillServiceImpl:3605-3660 直接改写了 getWaybillInfoByOrderIds 的原始 JSON 投影（技术方案 L178 明确要求上线前先核对外部调用方用途）。

**影响**

尚未升级读取新增字段 deliveryWaybillNos 的历史调用方会丢失多运单信息；依赖原始数据的外部同步方可能被静默破坏。

**建议**

历史单和非顺一单保持原有拼接字段语义，仅对分仓新单投影主包裹，将 deliveryWaybillNos 作为增量字段；上线前确认 getWaybillInfoByOrderIds 调用方清单。

<a id="issue-16"></a>

### Issue-16 P1 部分发货期间即向 CRM 推送主包裹轨迹，与技术方案约定相反

- finding_key: `5c3d98bd0ef9b78d`
- rule_id: `SPEC-002`
- category: `spec_correctness`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/impl/FreightWaybillLogisticsTrackServiceImpl.java:725`
- status: `open`

**证据**

技术方案 L123 明确写明“部分发货期间轨迹只存 SCM；主单完成后，才按原协议向 CRM 推主包裹轨迹”；而 FreightWaybillLogisticsTrackServiceImpl:725-732 与 1358-1365 均未检查 waybillState == COMPLETE 即推送主包裹轨迹。

**影响**

CRM 在收到整单已发货通知前就会收到物流轨迹消息，若 CRM 侧以轨迹到达驱动状态展示会与“对外仍为未发货”的契约冲突。

**建议**

与 CRM 研发书面确认：若坚持原方案，必须在两处推送前加 waybillState == COMPLETE 守卫；若已变更为允许提前推主包裹轨迹，则同步更新技术方案并补 CRM 联调验收用例。

<a id="issue-17"></a>

### Issue-17 P1 orderHasLogistics 对分仓单仅查主包裹，副包裹先有轨迹时误返回 false

- finding_key: `1a85b3b41bed3ae6`
- rule_id: `SPEC-003`
- category: `spec_correctness`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/controller/rpc/WaybillClientController.java:277`
- status: `open`

**证据**

技术方案 L177 要求 orderHasLogistics 保留“存在物流轨迹”的布尔含义；WaybillClientController:277-295 对分仓单仅检查主包裹轨迹。

**影响**

当主包裹暂无轨迹而副包裹已有物流轨迹时，对外查询会错误返回无轨迹。

**建议**

按规格确认：若保留“任意真实包裹存在轨迹即为 true”，应对分仓单检查全部有效包裹轨迹。

<a id="issue-18"></a>

### Issue-18 P1 人工按时间窗补查共享 5 秒总预算与 600ms 限频间隔冲突，10 页必超时

- finding_key: `4fd544706ef1a082`
- rule_id: `PERF-001`
- category: `performance`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/jushuitan/api/JushuitanNewApiManager.java:383`
- status: `open`

**证据**

JushuitanNewApiManager:216-254, 383-405, 548-588 在单次 Web 请求中为全部分页共享 5 秒总预算，默认限频 100 次/分（最小间隔 600ms），连续 10 页仅等待间隔已达 5.4 秒且重试从第 1 页重跑。

**影响**

大促或补录稍大时间窗时人工补查必定超时且无法推进进度。

**建议**

将大窗口人工补查改为带游标/分片进度的异步任务，或放宽并显式传递任务级时间预算（保留单次 HTTP 超时与商家限频）。

<a id="issue-19"></a>

### Issue-19 P1 出库时间窗补查缺少持久化水位，单次失败或停调超 5 分钟将漏掉已通知主单的后续换号

- finding_key: `d354493fcc7505d7`
- rule_id: `LOGIC-004`
- category: `business_logic`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/job/SyncShunyiSplitShipmentJob.java:73`
- status: `open`

**证据**

SyncShunyiSplitShipmentJob:73-101 每轮按 now - lookbackMinutes(5m) 计算窗口，失败仅调用 handleFail 且无持久化成功水位；而 recheckIncompleteWaybills 排除了已完成且已通知的主单。

**影响**

调度抖动、发版停机或接口限频超过 5 分钟时，该窗口内已通知主单的换号或出库逆转变更会被永久漏查，直到人工按时间段补查。

**建议**

按账号持久化最近成功扫描水位（含重叠秒数防边界漏单），仅整窗口成功后推进水位。

<a id="issue-20"></a>

### Issue-20 P2 混合单号人工补查中，新单失败会立即抛错并跳过同批历史单

- finding_key: `b59cf086b46ca450`
- rule_id: `LOGIC-005`
- category: `business_logic`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/facade/impl/WaybillFacadeImpl.java:333`
- status: `open`

**证据**

WaybillFacadeImpl:333-378 按单号补查遇到新链路失败立即 throw failures.values().iterator().next()，排在后面的历史单循环未执行；同文件时间范围模式已做两路独立执行后汇总。

**影响**

同批补查中一张新单限频或待分仓，会阻断同批原本可正常补查的历史单。

**建议**

对齐时间范围模式，新旧两路独立执行后统一汇总失败明细返回。

<a id="issue-21"></a>

### Issue-21 P2 新增 927 行核心巨类且持续扩大 8 个千行旧文件，分仓分支散落 6 个层级

- finding_key: `b87e8c9473908fdd`
- rule_id: `ARCH-001`
- category: `maintainability`
- location: `platform-supply-chain-service/platform-supply-chain-admin-service/src/main/java/cn/codemao/service/platform/supplychain/admin/service/ShunyiSplitShipmentService.java:67`
- status: `open`

**证据**

新建 ShunyiSplitShipmentService 单类 927 行、17 个构造依赖，且用 calculateStates(..., persist) 布尔参数混用校验与落库；同时 FreightWaybillServiceImpl(3849L)、Converts(2991L)、WaybillFacadeImpl(2021L)、BusinessBillFlowFacadeImpl(1772L) 等继续净增，usesJstSplitShipment() 分支散落在 Controller/Facade/Service/Converts/TrackService。

**影响**

同一出库单的校验、入账、状态汇总与通知依赖隐式调用顺序而非类型/事务边界，显著放大后续维护与回归风险。

**建议**

将 ShunyiSplitShipmentService 拆为子单快照、出库入账、包裹对账、状态汇总 4 个小用例并消除 persist 布尔开关；对外查询抽出统一 WaybillExternalProjection 投影类收口主包裹与状态映射。

## 剩余盲点

- 数据库MCP状态: 离线（脚本未集成数据库 MCP，仅提供静态上下文）。
- 命中空值风险专项规则，review 时应额外读取 references/nullability-gotchas.md。
