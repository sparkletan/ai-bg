---
doc_id: AI-BG-G0-02
title: "Gate-0 现场、部署与两仓运行逻辑证据"
version: "0.13"
date: 2026-12-23
updated: 2026-12-23
evidence_cutoff: 2026-12-23
audience: technical
owner: "产品经理和总架构师，现场责任人待确认"
purpose: "复核 E01～E17 的证据与限制"
status: "Gate-0 首次只读核验，未满足集成放行条件"
source_of_truth: false
source_refs: "7c9ee23，06-review.md F01、F02，Gate-0 现场与两仓源码核对"
related_code: "gooeto/gdp b9abb7c26913，aidevelop/gdp d308efa78558"
interfaces: "interfaces.csv I01～I12"
---

# Gate-0 现场、部署与两仓运行逻辑证据

[规划目录](README.md) · [核验结论](gate-0.md) · [现场与源码证据](gate-0-evidence.md) · [复用与复验清单](gate-0-reuse.md) · [验证方案](04-evaluation.md)

## 证据口径和复核边界

核查时间为 2026-12-23 中国标准时间。规划依据为 ai-bg 的 7c9ee23。现场只查 dev4 的目标代码位置、Git 引用、进程工作目录、服务状态、对应监听、容器清单、相关 Nginx 配置和目标源码。仅对已识别的经营测算服务进行一次本机只读健康检查，只保留布尔结论。没有提交业务请求、调用模型、访问数据库、读取真实对话、复制运行密钥或修改现场。未将源仓代码和运行日志复制到本规划仓。

|证据层|本轮能回答的问题|保留的限制|
|---|---|---|
|现场运行|哪个进程在运行，所在发布目录，是否有本机监听|不代表外部流量到达它，不代表健康资料能安全使用|
|部署声明|工作流、清单和代理文件声明了哪些依赖|无法据此认定某条规则已加载或生产使用了哪个构建|
|精确源码|某次提交具备的实现和分支，可核到文件及行号|不能证明线上启用、测试通过或已获得专业签审|
|待补证|当前授权、实际模型路线、审计留存、生产回执和责任签收|保持未知，不把未发现写成不存在|

下文 B 为业务仓 gooeto/gdp 的 main，A 为中台仓 aidevelop/gdp 的 release_prod。路径相对标记的仓库或 dev4 工作目录。行号只适用于本次基线。KA 表示知识助手，Worker 表示后台任务执行进程。

## E01　dev4 代码身份

|位置|当时的直接观察|判断|
|---|---|---|
|/srv/ai-bg|主分支 7c9ee239fdd720deed719cf3378399d3941153f5。没有目标三项应用的受版本控制文件|规划目录，不能作应用实例|
|/gdp|只有 .git，main 无提交，引用数为零，散装对象和包内对象均为零。origin 路径尾部为 tanyong/gdp。只读查远端 HEAD 和 main 得 b9abb7c26913f7bac6ccac127ae5d8fdda87364f|远端提交与 B 相同，不能据此断定两个仓永久同步，更不能把远端提交当 dev4 本机运行版本|
|/hcn|hcn-ty 主分支 6755a9bab1d71f687aa593efd0238dd6c4a10223，6 月 7 日。已跟踪代码无本地差异|HCN MVP 的历史基线，应用名为 api、worker、ai-gateway 等，与本次 GDP 目标不同|
|/hcn-review/ztmj-app 及 ztmj-hcn|前者 e5ee01ea5df6，后者 d2b4bea99275，均为 5 月代码|保留历史评审依据，不作为本期生产构建|
|/srv/ai-assistant|独立 ai-assistant 仓，所见 main 为 640b306f8690，含 ai-api、ai-worker 与报价应用|同属 AI 相关应用，不等于 A 的 ai-server|

在本机可见的项目目录、进程工作目录、运行容器和服务名中未建立当前 GDP 的 hcn-api、hcn-worker、ai-server 与生产请求的对应。当前命令路径未见 kubectl、k3s、kubelet、helm、argocd。该结果不排除其他机器、独立集群、托管控制面、别名部署或上游代理。未跨到未知主机探测。

## E02　HCN MVP 的具体可用性

/hcn 的 docs/README.md、docs/_index/ssot-map.yaml 与 docs/06-ai-knowledge/ai-assistant-governance.md 第 62～66 行需结合看。后者将 K-001、K-002、K-003 分别列作验收框架、合同与政策基线，保留人员签核和发布要求。

- apps/ai-gateway/src/app.ts 暴露应用元数据和健康快照。main.ts 导出这两个对象，health.test.ts 验证不依赖模型的脚手架。不能据此把该应用认定为当前 GDP 网关。
- apps/worker 和 apps/knowledge-indexer 当次目录各见 README。packages/ai-policy/src/index.ts 导出禁用动作、人工确认、风险级别及工具限制等。可借鉴分类，不能直接认定当前运行时已接入。
- 本机可见历史目录与 12 月目标源码分开验收。没有把旧策略编号直接映射成 BG 个案权限。

## E03　运行服务一，经营测算

systemd 的 qqlife-hcn-blood-sugar 处于 active，工作目录解析到 /srv/qqlife/gyt/hcn-blood-sugar/releases/20260831-daystage，Node 进程和本机监听相符。Nginx 的 qqlife-gyt.conf 第 42～43 行将应用 API 指向 qqlife_hcn_api，该上游在 qqlife-body.conf 第 6～7 行定义。结合进程监听确认配置指向该服务。

发布目录 server/index.js 第 51～58 行返回算法版本等健康状态，第 64 行起按 teams 和 company-runs 分派，并有参数、经营模拟和工作簿导出逻辑。直接本机健康响应中 ok 为真且有算法版本。站点配置第 51～55 行还可直接返回静态健康文字。**这说明“站点健康”“测算进程健康”“专业助手能用”分别需要证据。** 未读取任何测算记录。

## E04　运行服务二，王阿姨合成复核

systemd 的 hcn-wang42 处于 active，Python 进程工作目录为 /opt/hcn-wang42/releases/20261221-5d7fad36843e。站点配置引入 hcn-wang42.conf，片段第 2、20 行将复核入口转给本机排序处理器。对应监听存在。未发起复核调用。

- gateway.py 第 22～32 行实现本机模型适配，第 80～108 行区分页面确认和候选分类。页面可打开不能作为模型已经完成推理的证据。
- src/server.py 第 44～57 行限定事件、候选及合成文本，含长度、合法候选和敏感提示检查。src/dev4_model.py 第 72～91 行涉及候选比较及文本校验。
- 可复用其合成场景和候选对照思路。原型内的过滤不构成企业级同意管理、专业审核、审计和撤权证明。不得把原型作为真实资料的替代入口。

## E05　其他 AI 运行组件及两仓精确版本

dev4 的 /srv/ai-assistant-deploy/releases/20261215-p4api-0a675d9810ad 有 Node 工作进程，抽查到 quote-api、quote-worker、ai-worker，发布目录包含 ai-api 的知识、索引与检索模块。其已查应用源目录未定位到目标 GDP 助手路由。目录的存在不足以复用其中的业务权限或证明其向当前 HCN 提供模型。仅在取得服务映射后复议。

|对照源|Git 完整提交|本次核对办法|
|---|---|---|
|B 业务仓|b9abb7c26913f7bac6ccac127ae5d8fdda87364f|本机工作树仍为 341a1bd6d81b。通过独立临时 Git 对象目录读取最新 main，未切换原仓。与 dev4 /gdp 的远端 HEAD 相同|
|A 中台仓|d308efa78558251ee8bc974584a08b0db84c5279|本机与远端 release_prod 指针相同，按该提交核源码和部署声明|

B 从原工作树至最新提交，在 hcn-api、hcn-worker、ai-gateway、ai-server、ai-framework 和 ai-policy 范围内合计 19 个文件变化，包括健康账户、角色授权、服务标准及主数据同步等。对本次知识助手路由、Worker 知识助手目录、健康助手与知识助手节点、目标部署清单及配置模块另查差异。更新后的发布工作流及健康账户按新提交核对，不能将旧工作区整体等同于最新版本。

## E06　部署清单和镜像差异

|对象|B 中的代码或声明|A 中的代码或声明|放行缺口|
|---|---|---|---|
|业务应用|deploy/argocd/apps/hcn/base/kustomization.yaml 第 4～11 行列运行配置、API、独立命名的 HCN 网关、Worker、多端页面与侧栏|抽查的 HCN 适配器和范围服务不在 A|业务侧负责确认实际运行版本和调用出口|
|AI 服务|deploy/argocd/apps/ai-services 的 base 与 prod 覆盖含 ai-server 等，所查 base 清单未列 ai-gateway.yaml|对应 base 列 ai-gateway.yaml，prod 覆盖含 gdp-ai-gateway 镜像。该提交未跟踪 apps/ai-gateway 目录|清单与源码归属可能不同。须由构建记录确认镜像来自哪个仓及哪条流水线|
|版本定位|.gitea/workflows/deploy-k8s-prod.yaml 可选部署单元，HCN 与 AI 覆盖使用 prod 标签|AI 覆盖也使用 prod 标签|标签可指向不同内容。须补运行镜像内容摘要、发布记录和实际生效配置，不能以标签对齐|
|就绪检查|hcn-worker.yaml 第 89～97 行为健康探针。ai-server.yaml 第 79～87 行区分就绪与存活|A 应用层另有鉴权就绪项|探针不能证明业务入口已接到真实处理器|

**同名文件实证。** 下方为两仓 Git 对象标识前八位，差异只证明文件字节不同。个别文件可能仅有排版差异。

|相对文件|B|A|
|---|---|---|
|apps/ai-server/src/slices/health-agent/health-nodes.ts|a074adce|f7f1445f|
|apps/ai-server/src/slices/knowledge-assistant-agent/knowledge-assistant-nodes.ts|a7bfd1e9|0076d6e3|
|packages/ai-framework/src/llm/llm-call-context.ts|8177a09a|8177a09a|

## E07　从企微侧栏到业务 Worker

B 的 apps/hcn-wecom-sidebar/src/pages/SidebarPage.vue 加载知识助手页并读取会话上下文。apps/hcn-api/src/server.ts 第 1098～1103 行分派设置和企微侧栏知识助手请求。知识助手范围、会话、动作及结果分别由同一业务切片承接。

B 的 apps/hcn-worker/src/server.ts 第 921～922、1089～1092、1179 行有后台执行开关与显式适配器要求。packages/config/src/hcn-ai-platform.ts 第 38～47 行还核平台开关和基址，第 54～70 行校验应用与能力。worker 的 knowledge-assistant/ai-platform.runtime.ts 第 17～65 行装配上下文读取、平台适配和应用验证。清单中的运行配置引用没有证明这些开关当前生效。需分别查 Worker 是否消费队列、平台连接器是否有效及实际目标服务。

## E08　两类助手与网关路由

B 的 apps/ai-gateway/src/app.ts 第 17～18 行按路由表注册。routing/static-route-table.ts 第 120～124 行列文章、流式文章和草稿，authentication/authentication-service.ts 第 86、154～155 行有范围判断及路由记录。该表本身没有证明知识助手流量经它转发。

B 的 apps/hcn-worker/src/knowledge-assistant/ai-platform.adapter.ts 第 117～129、198～215 行组装签名，向配置基址下的知识助手发请求，并核会话标识。A 的 apps/ai-server/src/route.ts 第 151、197 行和 B 同文件第 153、201 行均将 HealthAgent 与 KnowledgeAssistant 分开注册。**本次 HCN 适配器直接引用的是后者的契约。** 中间是否经过代理、是否与另一助手共用权限、是否有单独应用策略，待查实际链路。

## E09　身份、授权与取数

B 的 knowledge-assistant.scope.ts 第 136～170 行校验范围令牌、到期、租户、企业、员工、会话类别、客户，并再次解析绑定及比较摘要。knowledge-assistant.actions.ts 第 181～187 行将授权传给动作。execution.worker.ts 第 1058～1083 行验证应用以及单聊或群客户映射版本，第 1091～1179 行核上下文覆盖、缺项、主体及消息一致性。

A 的 ai-server/src/app.ts 第 98～101、177～185 行设置认证与路由，shared/authentication/http-signature-auth.ts 第 83～126 行可见签名认证和受本地环境约束的开发分支。存在签名认证不能推出已核本人健康用途、家庭范围及临床角色资格。B 的 packages/ai-policy/src/index.ts 有风险和合规方法，在抽查的四个服务 src 目录按包名与方法名未取得直接串接的证据。不能排除别名、外部策略或其他运行路径。

## E10　后台作业、中止与迟到结果

B 的 execution.worker.ts 第 505～509、602～628 行要求适配器和应用验证，按锁领取作业。第 835～857 行检查租约所有者、递增令牌、终态与上游标识，避免旧执行覆盖。第 1202 行调用生成适配器，第 1662 行起处理过期租约。ai-platform.adapter.ts 第 216 行注明平台路径的终止在 HCN 本地完成。局部阻止采纳有基础，上游是否取消、在途结果是否需要影响登记要分别核验。已发请求不能在报表里改记为从未发生。

## E11　通用 HealthAgent 的无证分支

A 的 health-routes.ts 第 33～46 行构建 Agent 并传入工具注册表。server.ts 第 217 行初始化工具。health-nodes.ts 第 251～258 行根据知识库标识设置缺适配器原因，第 270～301 行在有工具时走工具路径、缺工具时仍可调用模型并返回答案及原因。第 322～353 行另一分支也可能同时给出回答及人工接手标志。B 在同一节点亦可见上述缺适配器标志。

必须分别验证“未获准发送”“有权但缺专业材料”和“普通沟通”。禁止路径应先拦，不能以最后出现拦截文案证明早先没有调用。仅凭这里的分支不能断言 HCN 的知识助手也走到同一节点。

## E12　知识助手内部已有的证据约束

A 的 knowledge-assistant-nodes.ts 第 1115～1181 行处理材料可用性及资料不足，第 1470～1500 行可见服务 SOP 分支核来源编号且 OK 需要非空来源。第 1644～1701 行按条件挂载知识与客户资料工具。第 1846～1866 行选择材料并校验不存在的引用，构造业务状态、答案、草稿、内容项和建议问题。不能从某一分支推断所有意图均强制有证。内容项、图片引用和可复核专业主张三者分开验。

## E13　专业证据在边界处尚未对齐

B 的 ai-platform.adapter.ts 第 24～26 行允许未传 references 时取空数组。第 203～213 行将 OK 映射为 grounded，evidence 固定为空数组，平台 references 与 contentItems 在另一结构中携带。第 245～246 行的纯文字恢复路径按不足处理。execution.worker.ts 第 774～819 行逐个验证实际传入的 evidence，未匹配上下文时额外授权缺失默认拒绝，第 913 行起写证据。空数组不会触发逐条检查。

因此不能把“返回 OK”“页面有附件”“逐条证据已验证”当成同一条件。需用一项必须有证的专业主张，沿中台输出、适配器、宿主落库、人工查看和停用复查五处对账。没有证据时停止对应专业候选，允许合法的固定澄清。这里没有断定现网已向客户发出无依据建议。

## E14　订单和回填是不同动作

A 的 health-agent.ts 第 145～146 行允许注入订单提供器。health-nodes.ts 第 545～568 行默认禁用，先查草稿再调用提供器，未接通时返回转人工。抽查的健康助手路由未见主动注入真实订单提供器。B 的知识助手 actions 第 718～805 行核回填权限、原稿、编辑版本与材料，第 891～1013 行含解析及返回状态。**回填输入区、用户确认发送、外部收到、订单生效分别举证。** BG 无需增加下单能力，隔离验证保持真实副作用为零。

## E15　健康状态的可复用基础

B 的 apps/hcn-api/src/slices/service/health-account.service.ts 有服务条目、团队和指标快照，以及事件发生时间。知识助手另有会话、答案版本、可见上下文和证据时点。源代码中存在这些局部结构，仍未获证能按发生时间、首次得知时间和当前权限重建同一人的服务决定。核验应加入 J24a 的迟报、J31 撤权、一次活动资格用完、协作只签回部分事项和服务期结束。

## E16　观测层不能由单个开关代表

两仓 packages/ai-framework/src/observability/index.ts 第 2 行的默认载荷采集为 true。llm/llm-call-context.ts 第 193、240、287 行使用该默认值或调用级配置。两仓 knowledge-assistant-agent.ts 第 87 行显式启用，knowledge-assistant-nodes.ts 第 157、1644、1669 行部分工具节点关闭。另有局部适配器按请求号和原因码记错。它们作用位置不同，不互相抵消。

真实情况取决于运行配置、采样、导出器、存储和清理策略。本轮未查看敏感日志。应使用无个人信息的专用合成标记逐层验证正常、异常、重试和取回，严禁用真实来话搜索日志。未核结果不得描述为已泄露或已脱敏。

## E17　就绪证据的层级

B 的 docs/06-project-hub/task-packets/HEALTH-AI-READINESS-001.json 第 6 行将目标限定为文档准备。A 的 apps/ai-server/test/health-agent-routes.test.ts 第 36～53 行等包含替身和检索范围用例。B 另有执行 Worker、平台适配与侧栏集成测试文件。本次仅查测试目标和源文件，未运行测试或认可既往通过率。技术探针、替身测试、真实适配器回放、业务签收和生产持续观察各自留证。

## 证据交接要求

复核者使用同版本代码定位以上锚点。若实际部署提交不同，标记差异，按新提交重新定位受影响条目。现场仅交受控证据编号、结论、采集时点及责任角色。真实调用体、客户号、密钥、完整运行配置和日志不进入规划仓。
