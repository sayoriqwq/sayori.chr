---
title: 消息
description: 入站人机效力权限边界、自然语言批准核对、跨节点传话两槽保真信封以及向 user 提问的呈现规范。设计跨节点传话、批准边界核对或提问格式时读
assertion: 入站表达按说话主体严格绑定效力权限，user 拥有全量七项效力而 agent 仅限三项主张类效力。跨节点传话以 agent 自身表达与必要 user 原话转述正交分槽并附机制盖章出处，底层沿宿主投递协议默认空闲排队送达
validity: confirmed
---
# Message

本页落实[意图](../theory/communication/intent.md)、[效力](../theory/primitive/validity.md)、[引领](../theory/communication/leadership.md)与跨会话通信中的消息保真规范

## Force

进入会话的自然语言表达由在岗主模型结合完整对话上下文直接辨认 `Intent` 与 `Validity.Form`，不在每轮对话热路径串接一比一前置分类器，也不要求人类手工逐行打标：

- **上下文直辨**：主模型在同一轮理解中逐项辨认诉求的 `Intent` 与[效力的 Form](../theory/primitive/validity.md#form)，其中 `Explore` 区分开放推敲与对抗反方 `Argue` 以抑制默认顺从偏差
- **人机效力分权**：说话主体与效力权限严格绑定。源自 user 本人直发或带原轮出处忠实转述的段落拥有全量七项 `Validity.Form`。agent 自身表达与总结仅允许持有 `Fact`、`Inference` 与 `Proposal` 三项，结构上禁止原发 `Direction`、`Preference`、`Decision` 与 `Approval` 四项判断类效力
- **义务分离**：是否需要等待对方回应归属持久化待决义务，不混入普通消息传递
- **批准的严宽平衡**：自然语言批准由主模型对照上下文与原话直接核实而无须强迫人工点击确认按钮，同时由三条规则守住边界：
  1. 只有源自 user 的明确表达或已登记批准指针具备产生或引用 `Approval` 的资格
  2. `Approval` 必须在原文中具备明确的具体外部动作对象与作用范围，缺少具体动作对象的表达仅按 `Decision` 处理，语义存疑时保守收紧
  3. 涉及不可逆或共享面动作时，执行前对照当前环境与 user 原话核对批准四要素，存疑即停在草稿请示 user

> 例：在对话热路径前置串接离散分类器做入站标注与批准双核复核，因缺少对话上文且过滤倍率仅为一比一，在纯追问回滚方案时产生高置信误报，见[一比一前置分类中间层](../cases/unity-ratio-pre-filter.md)

## Provenance

按[意图的 Attribution](../theory/communication/intent.md#attribution)，跨节点传话 `sy tell` 是通用的消息传递动作，不改变职责归属也不默认创建待决项：

- **两槽正交负载**：跨节点传话正文按来源物理分槽，即 agent 自身表达与必要的 user 原话转述及原轮入口分列，彻底隔离人机效力，严禁将 agent 推断与 user 原话混写
- **结构化信箱与懒拉起**：在原生扩展宿主中，传话经本地结构化信箱投递并校验目标 Station 与会话身份，彻底免除文本封帧伪造风险。目标为进行中 Task 的已退出 Mate 时自动按保存会话后台懒拉起接信，封闭宿主降级映射终端容器空闲排队投递并诚实返回状态

> 例：接手节点曾将通知非 user 当场发出误判为另一会话中的原批准无效，未回查原轮即要求重复确认，见[跨会话原批准被重复请示](../cases/cross-session-approval.md)

## Asking

按[引领的 Questions](../theory/communication/leadership.md#questions)规范向 user 提问的呈现方式：

- **聚焦未知**：提问仅围绕当前焦点最核心的未知展开，可从环境与记录查明的事实由 agent 先行查实
- **中性并列**：每个决策点并列呈现各选项的含义、代价与成立条件，默认保持客观中性
- **追问推荐**：仅在 user 明确追问推荐时给出建议与理由，作为共同推敲的起点，最终判断归 user

[Runtime](index.md)
