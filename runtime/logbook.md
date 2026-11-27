---
title: Logbook
description: 持久日志、本地易失状态、Task 文档与环境四类存储位置的职责划分，事件种类与理论出处对照，以及核心记录的上游契约。新增事件、划分存储边界或核对记录契约时读
assertion: 持久事件日志保存可追溯的协作事实，易失运行态独立存于本地状态，文档承载合同、依据与非受控外债挂账，环境作为现状唯一真源。读写共享单一强类型正交代数契约与唯一确定性聚合核，记录、核对、批准与消息投递各自沿边界独立成立
validity: confirmed
---
# Logbook

## Places

按 [Logbook](../theory/primitive/logbook.md) 与[效力的 Source](../theory/primitive/validity.md#source)，协作运行期涉及四类事实，按生命周期与真源属性物理分置：

| 位置 | 性质 | 承载内容 |
| --- | --- | --- |
| 事件存储 | 只追加日志 | 协作业务事件，覆盖 Task 生命周期、委托协议、汇报、Promise 型待决、验收、决定、批准与 Drift。写入前经单一结构契约校验，底层守卫只追加不可变属性 |
| 本地状态 | 易失运行态 | 随本机与进程变化的运行坐标与受控面活体句柄，包含启动占座、由活跃会话自身登记的绑定与忙闲状态、结构化节点信箱、唤醒消费游标、受管后台进程回执、Station 焦点与视图偏好，按需覆写 |
| Task 记录 | 当前状态 | 权威文档承载合同、Spec、设计依据、证据、非受控面 Footprint 挂账与交付回执。动态进度、责任、待决与结果由事件存储确定性折叠 |
| 环境 | 实时现状 | 对 Git、工作区目录、容器、进程与外部系统的受限查询，输出存在、缺失与未知三态，注明观察时间与覆盖范围 |

- **可信信封**：每条落盘记录由全局递增序号、可信信封与业务事实三部分正交组合。信封包含语义化协议版本、事件标识、写入方所属 [Station](station.md#identity)、三态来源与时间戳。可信运行上下文在写入边界统一盖章，信封中的 Station 恒等于真实写入者自身，禁止跨节点代写冒名，受影响的目标节点与受派对象在事实载荷内显式声明。语义化版本用于区隔兼容演进与破坏性升级
- **读写对称**：写入与读取共享同一强类型代数契约，事件内部生命周期变体与目标维度以互斥变体建模以排除非法字段组合，后续状态变迁仅追加增量事实而不允许篡改原登记字段。读侧遇结构失配严格报错，严禁静默回退默认值，身份核验仅读取本地绑定与目标记录
- **确定性折叠**：整套引擎共享唯一不可变聚合核，严格按单调递增序号与唯一事件标识消费有序事件段，同一对象的多条事件按最大序号确定性折叠出当前状态，例如 Task、Delegation、Pending、Drift 与 Decision 各自按工作区唯一标识折叠，Report 严格按显式工作标识与所属 Station 索引。视图展示、状态刷新与门禁判定全部由该聚合核纯函数派生，避免多处重复折叠

> 例：汇报写入曾放行新字段而读侧严格校验拒读，且身份核验先解码全库并将结构错误笼统包装为身份故障，导致整个 Firstmate 工具瘫痪，见[结构失配掩盖身份报错](../cases/schema-error-masked-identity.md)

## Events

事件存储保存具备协作语义的事实，具体字段与键名在实现仓定义，各类事件与理论概念的映射如下：

| 事件 | 理论出处 | 语义 |
| --- | --- | --- |
| Task 开立与状态切换 | [Task](../theory/delivery/task.md) | 开立工作域并区分暂缓、进行中与已完成三种在场状态，支持自闭环推进而不强绑下派委托 |
| 负责变更 | [负责](../theory/primitive/ownership.md) | 登记或移交某项 Task 的当前负责人 |
| 委托开立与结束 | [职责树的 Ranks](../theory/agency/crew.md#ranks)与[交接](../theory/agency/handoff.md) | 按唯一委托标识建立与终止叶节点 Sailor 的具体切片工单，由约定结束方以自身 Station 信封签发结束 |
| 汇报 | [Task 的 Progress](../theory/delivery/task.md#progress) 与[交接的 Return](../theory/agency/handoff.md#return) | 结构化进展与交回汇报，一次记录供分层阅读 |
| 缺报 | [交接的 Return](../theory/agency/handoff.md#return)与[效力的 Evidence](../theory/primitive/validity.md#evidence) | 节点结束、交回或对账时缺少最新汇报的客观记录 |
| 交回 | [交接的 Return](../theory/agency/handoff.md#return) | 关联最新汇报与目标核对方的成果交付事实，验收落槌即当场结算 |
| 待决项 | [Task 的 Information](../theory/delivery/task.md#information) 与[职责树的 Notify](../theory/agency/crew.md#notify) | 持久化 Promise 形态的可等待挂起义务，覆盖执行中途待 user 决定与阻塞两类的开启与结案，普通传话与成果交回不入此表 |
| 验收结论 | [验收](../theory/delivery/acceptance.md) | 对一次交回的非作者验收判断，支持追加更正并以最新为准，范围修订经独立决定事件原子并列记录 |
| 阶段收口 | [收口的 Levels](../theory/delivery/closeout.md#levels) | Spec 或阶段切片的交付收口记录，必填本轮复盘结局，所属 Task 保持活跃延续 |
| 任务撤除 | [收口的 Levels](../theory/delivery/closeout.md#levels) | Task 的终结退出记录，必填本轮复盘结局与显式剩余责任去向，覆盖一次性 Task 完成、取消弃置与常驻 Task 清退 |
| 决定 | [决定的 Logbook](../theory/communication/decision.md#logbook) | 已形成的决定，含轻重、明示或推断理由与取代指向 |
| 批准 | [批准](../theory/agency/approval.md) | user 授予的动作批准及其原轮依据与四维范围 |
| Drift | [Drift](../theory/evolution/drift.md) | 一次偏差的结构化事实、归因与生命周期变迁 |

[Footprint](../theory/agency/footprint.md) 不进入事件存储账本：受控面活体由本地运行状态持有句柄并实时探活，工作区工程残留由工作区基座确定性盘点，非受控面临时外债记入所属 Task 记录并随 Mate 收口核销

## Contracts

理论交给协作层的核心记录契约：

- **Report**：表达作者对进展与交回的结构化声明，具体字段定义落在实现仓文档。一次记录同时支撑首层重点阅读与按需展开依据，影响判断的例外进入首层，按显式工作标识查询且绝不跨工作回退。成果核对归属[验收](../theory/delivery/acceptance.md)，现状查证归属环境观察，动作放行归属[批准](../theory/agency/approval.md)，四者各自独立成立
- **工作范围**：按[工作范围的 Expression](../theory/delivery/coverage.md#expression)，种类 Agreed、Implied、Outside、完成状态与环境观察独立记录与呈现。呈现载体按[形态的 Realization](architecture.md#realization)分级，原生扩展宿主通过结构化视图与纯文字符号分层展示，封闭宿主以输出中的红黄绿格式标记承载。Outside 仅在写明实际影响或需扩大批准范围时进入留意视角
- **Pending**：遵循请求方到兑现方的 Promise 语义，仅承载执行中途必须等待对方回应的挂起义务，即待 user 决定与阻塞两类，成果交回走独立交回事件。面向 user 的待决永不触发 agent 自动唤醒，普通无需等待回复的消息统一走[消息通道](message.md)。取代旧待决时由写侧原子产出旧项结案与新项开启两条事实，避免隐式关闭
- **批准**：记录动作、工作、条件、时效四维范围与 user 原话及原轮入口。执行前与跨会话交接时直接对照原轮依据与后续变化核对范围
- **决定**：记录选定去向、轻重、明示与推断理由及取代指向，写入后返回序号与出处供告知 user，支持确定性导出可读的 Decision Log。验收期间若伴随范围修订，与验收结论原子同批写入而不挂脆弱外键
- **Drift**：拆分预期、实际与证据入口，缺失项显式留空。观察事实 Fact 与原因假设 Inference 分字段记录，按只追加事件折叠生命周期，涵盖未处理、已处理、已验证与已复发四个状态
- **外部指针**：[Issue](../theory/delivery/issue.md#selection) 的模板位置与 [Ticket](../theory/delivery/ticket.md#composition) 的切分存放归属[工作区基座](../dev/index.md)与消费工作区约定。协作层在事件中只保存指向它们的入口指针

[Runtime](index.md)
