---
title: 收口
description: 一件工作或一个 Task 结束时怎样收尾：解耦工作收口与 Task 撤除、完成复盘、落实记录持久化与 Footprint 结局、区分保留与处置并向 user 给出逐项回执。阶段交付或任务撤除时读
assertion: 收口解耦为工作收口与 Task 撤除两层。收口分别核对经验复盘、记录持久化、Footprint 结局与职责转交，保留价值、正式归属与最终处置独立判断，版本提交在差异审阅窗口后完成落盘
validity: confirmed
---
# Closeout

## Levels

收口按作用范围分为两个正交层次，避免将阶段交付与撤除整个注意力域混为一谈：

| 层次 | 触发时机 | 处置范围 | 对 Task 的影响 |
| --- | --- | --- | --- |
| 工作收口 | Spec 交付、阶段切片完成或委托结束 | 先将本阶段文档与结论持久化提交，再部分清退已关闭的 Ticket、已消化的调研与被取代的旧 Spec，同步清退本阶段受控面临时占留并核销阶段非受控外债，给出交付回执 | 所属 Task 保持活跃延续，工作目录仅保留此刻仍有效的上下文 |
| Task 撤除 | 一次性 Task 目标达成、工作取消或 user 明确下达常驻 Task 清退 | 清退 Task 级长期载体、剩余工作目录与遗留 Footprint，转交剩余责任并退出工作载体 | 整个域退出注意力 |

Ticket 交回由上层核对验收，Sailor 在委托结束前保持存活以备追问。收口与 [Acceptance](acceptance.md)、对外交付分属独立事实，取消或弃置任务可直接走 Task 撤除而无须强行伪造验收结论。收口中的外部动作仍按 [Approval](../agency/approval.md) 核对。user 下达收口指令所涵盖的删除批准限于落在本次工作专属受控范围内的临时占留，落在共享环境或不可逆的删除仍按 [Gate](../agency/approval.md#gate) 逐项核对

## Steps

1. **复盘**：经验找到去处
2. **落盘**：在差异审阅窗口后完成本次工作记录的持久化提交，见[变更的 Review](change.md#review)
3. **结局**：剩余职责与所属层级的 Footprint 都有明确结局
4. **回执**：逐项告诉 user

## Review

收回之前，回看值得复用的经历：

- 哪些做法有效
- 哪里偏离了要求
- 什么事实支持这一结论

经验按用途去向：

- **当场消化**：当前工作就能用上的，无须长期保存
- **[Drift](../evolution/drift.md)**：一次偏差
- **[进化](../evolution/index.md)**：可能改变理论或运行方式的建议

没有新经验时如实收口。user 可以明确决定跳过某次复盘，agent 不静默省略

## Ending

这次工作负责的每件事，按 [Ownership 的 Ending](../primitive/ownership.md#ending) 归位或转交：

| Object | Ending |
| --- | --- |
| 交付成果与有长期用途的知识 | 经 [Acceptance](acceptance.md) 核对并在回执中给出真源指针，转交 user，先于清理 |
| 延期、未做的事项，本来就有的缺陷 | 转交：写明交给谁、记在哪里、对方是否已接收。没有接手方时交还 user |
| 阶段级或 Task 级 [Footprint](../agency/footprint.md) | 受控面经实时探活与确定性环境盘点逐项清退，非受控面对照 Task 记录核销，见 [Footprint 的 Ending](../agency/footprint.md#ending) |

残留的 Footprint 会被之后的 agent 当成现状，见 [Validity 的 Source](../primitive/validity.md#source)。清理失败或被阻塞时保留真实状态，仍在使用的资源保留到用途结束

- **保留与处置分离**：资源的保留价值、正式归属位置与问题是否已处置完毕属于三个独立判断。为材料记录保管人或转移存放位置属于信息登记，正式归位与撤除冗余副本须分别落实
- **记录与 Footprint 分离**：过程记录载体的持久化提交属于 [Logbook](../primitive/logbook.md) 落盘，与外部 Footprint 清理分别核实并在差异审阅窗口后完成

> 例：整理现用配置目录时确认旧材料具有保留价值并指派保管人即宣告收口，导致历史源码滞留现用目录且已合入分支仍未删除，见[保留材料误作完成处置](../../cases/preservation-is-not-disposition.md)

## Receipt

回执逐项列出，每一项写明范围与状态：

- **范围**：按 [Coverage](coverage.md)。Implied 与 Outside 逐项写明，Agreed 可以简写，user 接受的问题留一行
- **状态**：做了、没做，以及去向

另外列出：

- **记录**：已持久化提交的文档、结论与仍待审阅的差异现场
- **Footprint**：清退或还原了什么，经 user 明确承接保留了什么
- **阻塞**：还有什么卡住

回执之后，工作收口保留所属 Task 活跃，Task 撤除让整个域退出注意力，未结束的部分保持可见

[Delivery](index.md)
