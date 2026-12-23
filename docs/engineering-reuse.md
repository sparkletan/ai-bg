---
doc_id: AI-BG-BUILD-01
title: "Q1  本机系统的知识能力与建设取舍"
version: "0.13"
date: 2026-12-23
updated: 2026-12-23
evidence_cutoff: 2026-12-23
audience: technical
owner: "产品经理与总架构师，专业内容待授权责任人签审"
purpose: "分清可复用的代码、待改造的链路和待补齐的证据"
status: "V0.13 冻结范围内的建设规划，未启动实施或试验"
source_of_truth: false
source_refs: "a1e045e，9f340f7，06-review.md F03"
related_code: "本机三个工作树的静态证据见 engineering-reuse.md"
interfaces: "interfaces.csv I01～I12 拟议契约"
---

# Q1  本机系统的知识能力与建设取舍

[规划目录](README.md) · [总方案](engineering-overview.md) · [产品需求](01-prd.md) · [总体架构](02-architecture.md) · [并行计划](05-plan.md)

**决策建议。** 保留已有业务主数据维护入口和中台资料工具。优先补足原文到主张、主张到准用、准用到业务决定这三段联系。先证实一名编辑签过的内容能按用途使用、能立即停用，再决定是否需要独立平台。没有依据要求团队重新录入整套食材数据。

## 1　核验范围与未来归并

|标识|本机工作树和提交|本次用途|未来改动的归并责任建议|
|---|---|---|---|
|B|指定的 GDP 业务仓，main，a7fd7d9b67，12 月 15 日|HCN 业务端、知识表、营养维护、知识助手接收|HCN 发布负责人核对实际构建后，选择对应受保护主线及评审人|
|A|指定 AI 目录下 gdp，release_prod，d308efa78，12 月 15 日|AI Web、资料处理、检索和服务路由的比较基线|中台发布负责人先证实现网对应提交，再从其批准的后继集成线归并。禁止直接改生产分支|
|D|同目录 gdp-develop，develop，7cff5369e，12 月 11 日|候选辅助能力与版本差异|由同一中台负责人评估逐项迁入，需回归，不从目录名或提交日期推断包含关系|

行号对应上述本机快照，路径相对各工作树。B 内同名 AI 模块不自动算作 A 的部署内容。以本表替代本轮选型中的旧业务仓样本。[首轮 Gate-0](gate-0.md)保留作历史记录。此轮未借用远端代码推断本机能力，未核在线开关、真实数据行数、迁移生效、权限或生产调用。下文“继承”仅指设计和候选代码可复用。

## 2　可以逐项复查的证据

|编号|本机文件和定位|静态所见|判断和下一项验证|
|---|---|---|---|
|L01|B · packages/db/src/schema/professional-knowledge.ts 15、69–190、201、281、367、435|有批次、条目、来源引用、场景、角色、禁止输出、签审字段、有效期、营养运动心理细项及安全规则|优先试映射此模型。检查能否存多来源限定、分用途批准、不可变修订和独立签名，表存在不能证明流程运行|
|L02|B · packages/db/migrations/hcn/0008_professional_knowledge_tables.sql、0012_professional_knowledge_rag_consistency.sql、0022_hcn_prefix_ai_wecom_tables.sql|业务文档与片段有本地关联和约束。历史命名曾调整|核实迁移顺序、当前主键和遗留引用。不能把中台片段 ID 直接填入 GDP 本地外键|
|L03|B · packages/db/src/schema/nutrition-meal-knowledge.ts 13、63、137、202、365、448、522、592、659、718|已有摄入、画像、地区、食材、菜品、模板、交换和反馈建模|继承业务标识及量值。由数据负责人另查来源、覆盖、缺项、质量与版本，不能据表结构声称已有完整食物库|
|L04|B · apps/hcn-web/src/features/settings/pages/NutritionKnowledgePage.vue 1903、2103、2215、2290、2495，apps/hcn-api/src/slices/knowledge/nutrition-knowledge.service.ts 74–170、197–227|有维护、送审及状态转换，涉及发布后编辑和停用再启用|继承业务页。重启条目后仍须重验专业准用和依赖版本，不能自动复活旧计算|
|L05|B · apps/hcn-api/src/slices/knowledge-assistant/knowledge-assistant.scope.ts 134–148|签名快照和过期校验|复用身份上下文，增加特定用途、家庭范围、实时撤销与专业能力校验|
|L06|B · apps/hcn-worker/src/knowledge-assistant/ai-platform.adapter.ts 24–26、198–216、245–246，execution.worker.ts 774–819（同目录）|同步回复把 OK 映成 grounded，业务 evidence 为空数组，另一路保留 platformOutput.references 和内容。终止处理有本地边界|保留通用展示兼容，新增逐主张证据接收。不能凭状态串、非空文本或停止本地显示证明取证成功或上游停止|
|L07|A · apps/ai-web/src/pages/knowledge/ 下 knowledge-library-wizard.vue 95–180、knowledge-library-detail.vue 165–229、326、knowledge-library-hit-test.vue|文件、问答、表格、分段、片段维护与命中测试有入口。局部审计入口仍有占位提示|复用资料体验与命中试验。另需条件、分歧、独立复核、撤销影响页|
|L08|A · 同目录 use-knowledge-library.ts 1812、3188–3213，packages/db/src/schema/ai/knowledge-libraries.ts 272 附近|有配置恢复提示、来源追踪和检索测试结构|配置回退不能证明原文、索引与规则已经一起恢复。建立原文版与片段版的对照|
|L09|A · apps/ai-data/src/slices/knowledge/knowledge.pipeline.ts 29 起、library/knowledge-library.service.ts 550、648、856、879|存在材料加载、切分、向量化、扩充和问答处理线索|复用获准资料加工，增加原文起止、切分版、授权投影及撤回检查，不能自动将扩写转为主张|
|L10|A · apps/ai-web/src/pages/enterprise-knowledge/enterprise-knowledge-assets-page.vue 425、484–505，apps/ai-web/src/pages/knowledge-governance-page.vue 315|协作者、资产与时效治理入口可借用|专业资格、作者回避、异议裁决与签名范围要另核|
|L11|A · apps/ai-server/src/slices/knowledge-assistant-agent/knowledge-assistant-nodes.ts 1489、1848–1866|可见 SOP 来源编号及内容项组装|沿请求号检查是否能将合法原文位置、用途、有效版本逐条传回 L06。未证明覆盖强制证据|
|L12|D · apps/ai-web/src/pages/knowledge/knowledge-library-auxiliary-options.vue 6–8、knowledge-library-auxiliary-cards.vue 77，apps/ai-data/src/slices/knowledge/knowledge-auxiliary.service.ts 25、38、48、327|目录、摘要、命中测试问题等辅助加工候选|先在获准合成材料看定位正确率和编辑改动量。不能据 D 断定 A 已上线或专业审签已存在|

L02 的本地约束只保护一套库中的引用。建议登记“来源系统、原件标识、原件版、定位、内容摘要值、权利版”与“业务对象种类、标识、版本”的映射。找不到对应原件、摘要值变化或一对多有歧义时列待核。去重先核版本与权利，原有业务记录不批量改写。

## 3　七项缺口怎样影响投入

|沿用编号|复用及改造|必须新增或补证|未取得前可交付|
|---|---|---|---|
|G1 路由|L05–L06、L11 对齐任务号|两仓发布人签认构建、入口、开关、旁路与负责人|调用图与入口核验表|
|G2 鉴权|L05 的范围校验与 L10 的协作权限分开|I01 双端核权、I10 即时拒用、重试及导出测试|角色用途矩阵|
|G3 无证阻断|L06、L08、L09、L11 逐主张对应|I04 必需证据清单、部分命中拒收与缺项码|空、错、过期和部分覆盖的预期|
|G4 业务动作|保留现行人工权限，专业草稿独立展示|I09 幂等、回执与权限重验。知识工作台没有客户执行权|只读评审样稿|
|G5 长期状态|L03–L04 主数据与 HCN 个人事件分离|事件双时间、限域签回、旧稿和报告依赖失效|D19/D20 时点对照|
|G6 观测|复用可证明不含正文的追踪字段|V11 全路径标记检查、异常脱敏、禁止正文进入通用日志|允许字段清单及拒收样稿|
|G7 验收|L07 的命中测试仅作技术检查|隔离环境、双端回退、岗位和按入口独立验收|反例、评审表与容量估算|

**优先顺序。** 先查 L06 与 L11 之间的专业证据交接。再做 L01 对五张样卡的逐字段映射和 L04 停用恢复推演。最后用 L07–L10 确认工作台哪些页面能承载专业审校。检索到的专业表在所查范围不足以证明跨十域的通用作业链存在，团队应先展示能写入、审签、拒用、追溯的同一条记录。若已有合格能力，以接入替代重建。

## 4　下一次架构核验怎样裁决

同一张 KD02 由业务数据、学术、中台、HCN 发布负责人分别给出业务版、签审版、来源索引版及最后采纳时的版本。逐项演示改口、食材改版、恢复旧备份。四条引用能闭合且独立撤回才选既有登记位置。若专业表只适合存条目，保留条目标识，在同一治理职责下扩展版本和关系登记。若两仓已有重复主档，先指定唯一写入方，另一端只读引用，未完成对照的条目隔离。未决问题登记到[并行计划](05-plan.md)，不能用分支名称或一次页面展示代签。
