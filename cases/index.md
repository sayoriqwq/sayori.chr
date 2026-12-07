---
title: 精选案例
description: 已被理论或设计吸收的真实偏差案例库，保存预期、实际、证据与归因，供规则正文链接回溯。查看某条规则背后的真实反例或核对偏差依据时读
assertion: 这里保存已被理论或设计正式吸收的脱敏经典 Drift，按预期、实际、证据与归因组织，使每条规则的反例都可回溯到真实经历
validity: confirmed
---
# Cases

## Admission

本目录只收录已被[理论](../theory/index.md)或[设计](../runtime/index.md)正式吸收并链接引用的典型偏差，运行期全量原始 Drift 仍留在各工作区的事件存储中，详见[回路的 Drift](../runtime/loop.md#drift)

每条案例按 [Drift](../theory/evolution/drift.md) 拆开预期、实际、证据与归因，剔除具体消费工作区的私密业务路径，保留可核对的事实要点

## Modules

| Module | Description |
| --- | --- |
| [Single Screen Tab](single-screen-tab.md) | 派活默认分屏破坏单屏单 agent 注意力边界的真实案例。核对标签页布局规则时读 |
| [Attention Layout Timeout](attention-layout-timeout.md) | 事件写入夹带容器布局操作导致超时报错的真实案例。核对存储与容器端口隔离时读 |
| [Schema Error Masked Identity](schema-error-masked-identity.md) | 读写结构契约不对称且底层解码失败被笼统包装成身份错误的真实案例。核对读写对称与错误诚实原则时读 |
| [Return Missing Declaration](return-missing-declaration.md) | 派活与交回、验收前置声明不对称导致交回无法结算的真实案例。核对对称声明规则时读 |
| [Confirmedby Deadlock](confirmedby-deadlock.md) | 用自由文本确认方并耦合验收与退站导致委托永久死锁的真实案例。核对三事实分离与作用域身份规则时读 |
| [Focused Retired Tab](focused-retired-tab.md) | 退站时独占空标签页因持有焦点而被跳过清理的真实案例。核对退站释放规则时读 |
| [Focus Drift Reload Replay](focus-drift-reload-replay.md) | 移交后台后前台焦点停滞以及会话重载重复唤醒旧待决项的真实案例。核对焦点转场与送达去重规则时读 |
| [Branch Goal Approval](branch-goal-approval.md) | 分叉命令附带讨论目标被误当成新任务实施批准门槛的真实案例。核对分支语义边界时读 |
| [Entered Node Voice](entered-node-voice.md) | user 直接进入执行节点后仍按向上层汇报口径索要额外确认的真实案例。核对职责树直接进入规则时读 |
| [Reentry Overload](reentry-overload.md) | 离开数天后状态视图过滤为空、只能读决策清单与长简报导致判断困难的真实案例。核对视图四视角与回归定位时读 |
| [Abstract Delivery](abstract-delivery.md) | 交付说明只列内部结构术语与提交号而未说明实际变化导致看不懂的真实案例。核对理解负担与视图首层表达时读 |
| [Silent Report Failure](silent-report-failure.md) | 汇报写入失败后节点仍声明结束导致上层沉默无知的真实案例。核对交回阻断与唤醒规则时读 |
| [Cross Session Approval](cross-session-approval.md) | 将跨会话通知非本人当场发送误判为原批准无效而重复请示的真实案例。核对消息出处与批准核对分离时读 |
| [Domains As One Tree](domains-as-one-tree.md) | 将两个独立工作区误读为同一棵职责树导致前置衍生阻塞验证的真实案例。核对多工作区领域隔离时读 |
| [Foreign Worktrees Noise](foreign-worktrees-noise.md) | 环境检查跨工作区扫描共享仓库导致外区工作树淹没本区发现的真实案例。核对环境观察作用域边界时读 |
| [Git Hygiene Gap](git-hygiene-gap.md) | 缺少统一工程卫生规则导致已合入工作树、草稿分支与忽略规则长期残留的真实案例。核对工程层归层边界时读 |
| [Storage Contract Mismatch](storage-contract-mismatch.md) | 单元测试替身全部通过但真实存储消费者因接口签名与挂载一致性差异失败的真实案例。核对三层完成度与边界验证时读 |
| [Preservation Is Not Disposition](preservation-is-not-disposition.md) | 确认文件具有保留价值并指派保管人后便停止推进，导致历史材料滞留现用配置目录且已合入分支未撤除的真实案例。核对收口处置与工作树清退边界时读 |
| [Test Output Outside Task](test-output-outside-task.md) | 离线验证探针因缺失路径字段在工作区根目录生成意外目录，清退时仅检查已登记工作树与任务目录而漏检的真实案例。核对工作树清退核查范围时读 |
| [Unity Ratio Pre Filter](unity-ratio-pre-filter.md) | 在主模型每轮必醒的对话热路径串接无过滤倍率的前置分类模型，并用非生成接口强填生成契约导致误报与替身失真的真实案例。核对辅助模型漏斗准入与消息语义边界时读 |
| [Tell Boundary Drift](tell-boundary-drift.md) | 跨节点传话从出处保真信封泛化为全员公共进度群聊并叠加逐条唤醒，导致横切耦合与成本失控的真实案例。核对传话关系边界、Sailor 上行通道锁定与分桶合批唤醒时读 |

[Repository](../index.md)
