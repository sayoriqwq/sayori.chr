---
title: 消息
description: 通用入站语义标注、人机效力权限边界、跨节点传话两槽保真信封以及向 user 提问的呈现规范。设计入站语义分析、跨节点传话、批准平衡或提问格式时读
assertion: 入站自然语言表达经通用语义标注在原文之外分清 Intent 与 Validity.Form，user 拥有全量七项效力而 agent 仅限三项主张类效力。跨节点传话以 agent 自身表达与必要 user 原话转述正交分槽并附机制盖章出处，底层沿宿主投递协议默认空闲排队送达
validity: confirmed
---
# Message

本页落实[意图](../theory/communication/intent.md)、[效力](../theory/primitive/validity.md)、[引领](../theory/communication/leadership.md)与跨会话通信中的消息保真规范

## Annotation

所有进入会话的自然语言表达共享一套通用入站语义标注协议，用于在原文之外明确辨清语义与约束效力，既适用于 user 直发入站前的自动语义分析，也由跨节点传话直接沿用，不再要求人类手工逐行打标：

- **两条正交轴**：逐点拆解每段诉求的 `Intent` 与 `Validity.Form`。`Intent` 区分 `Ask`、`Explore` 与 `Instruct`，其中 `Explore` 显式区分开放推敲与对抗反方 `Argue` 以抑制默认顺从偏差。`Validity.Form` 原样复用[效力的 Form](../theory/primitive/validity.md#form)七项定义
- **人机效力分权**：说话主体与效力权限严格绑定。源自 user 本人直发或带原轮出处忠实转述的段落拥有全量七项 `Validity.Form`。agent 自身表达与总结仅允许标注 `Fact`、`Inference` 与 `Proposal` 三项，结构上禁止原发 `Direction`、`Preference`、`Decision` 与 `Approval` 四项判断类效力
- **独立边界**：焦点是否偏离归属 Station 运行态上下文，是否需要等待回应归属持久化待决义务，二者不混入通用消息标注
- **批准的严宽平衡**：自然语言批准经语义分析识别而无须强迫人工点击确认按钮，同时由三条规则守住边界：
  1. 只有源自 user 的表达或已登记批准指针具备产生或引用 `Approval` 的资格
  2. `Approval` 必须携带从原文抽取出的具体外部动作对象与原文引句，抽不出明确动作对象的表达强制降级为 `Decision`，语义存疑时保守收紧
  3. 涉及不可逆或共享面动作时，前置语义分析与主模型结合当前上下文与原文引句作静默双核复核，任一方存疑即停在草稿请示 user

## Provenance

按[意图的 Attribution](../theory/communication/intent.md#attribution)，跨节点传话 `sy tell` 是通用的消息传递与标注动作，不改变职责归属也不默认创建待决项：

- **两槽正交负载**：跨节点传话正文按来源物理分槽，即 agent 自身表达与必要的 user 原话转述及原轮入口分列，彻底隔离人机效力，严禁将 agent 推断与 user 原话混写
- **机制盖章信封**：传输信封由机制确定性盖章发送方身份、通道、可选的强类型账本指针与显式行数封帧，防止正文内容伪造信封头。未涉及 user 转述或决定引用时不强迫填写空洞入口字段
- **宿主投递协议**：底层直接映射终端容器的投递协议，按目标 Station 坐标送达，默认采用空闲排队以免打断对方正在进行的回合，仅在显式要求紧急介入时即时插入，并诚实记录送达、失败或窗格缺失状态

> 例：接手节点曾将通知非 user 当场发出误判为另一会话中的原批准无效，未回查原轮即要求重复确认，见[跨会话原批准被重复请示](../cases/cross-session-approval.md)

## Asking

按[引领的 Questions](../theory/communication/leadership.md#questions)规范向 user 提问的呈现方式：

- **聚焦未知**：提问仅围绕当前焦点最核心的未知展开，可从环境与记录查明的事实由 agent 先行查实
- **中性并列**：每个决策点并列呈现各选项的含义、代价与成立条件，默认保持客观中性
- **追问推荐**：仅在 user 明确追问推荐时给出建议与理由，作为共同推敲的起点，最终判断归 user

[Runtime](index.md)
