---
title: Git 规约
description: 将变更理论与收口理论落实到 Git 工程体系：产品仓与版本化记录宿主仓的职责分界、Attempt 到 Run 的变基整理、单次与常驻工作树生命周期、四步清退核查与按职责忽略基座。设计 Git 配置、脚本或工程 Skill 时读
assertion: Git 规约将变更与收口理论落地为静态基座配置、确定性巡检与工程 Skill，严格区分版本化记录提交与外部 Footprint，明确产品仓变基语义整理、两类工作树清退时机与四步现场核查
validity: confirmed
---
# Git

## Mapping

本页将[变更](../theory/delivery/change.md)、[Task 的 Lifetime](../theory/delivery/task.md#lifetime)与[收口](../theory/delivery/closeout.md)实例化到 Git 工程体系，并按[载体分流规则](index.md#realization)分配至三类载体：

| 上游依据 | 落实载体 | 在工作区基座中的具体形态 |
| --- | --- | --- |
| [变更的 Carrier](../theory/delivery/change.md#carrier) | 静态基座配置 | 工作区薄入口扩展槽显式声明产品仓与版本化记录宿主仓的公开性，标准 `.gitignore` 按五类职责分层 |
| [变更的 Review](../theory/delivery/change.md#review) | 静态基座配置 | 工作区基座常驻声明 user 差异审阅窗口纪律与收口必落盘约束 |
| [变更的 Isolation](../theory/delivery/change.md#isolation) | 确定性检查机制 | 工作区基座独立的轻量确定性巡检脚本，扫描本区已合入工作树、未忽略嵌套仓与超阈值大文件，独立于协作层运行 |
| [变更的 Integration](../theory/delivery/change.md#integration) | 工程流程与按需 Skill | 提审或合入主干前基于目标主干变基，按文件级粗粒度重整为 Conventional Commits 语义提交并甄别公开泄露 |
| [变更的 Review](../theory/delivery/change.md#review)与[收口](../theory/delivery/closeout.md) | 独立工程 Skill | Git 收口清退 Skill，落实 Mate 分权提交、冲突升级 Firstmate、保护他人未提交现场与四步工作树清退核查 |

## Semantics

在 Git 中严格守住 [Logbook](../theory/primitive/logbook.md) 与 [Footprint](../theory/agency/footprint.md) 的正交边界：

- **产品仓**：承载代码、理论或公开分发包的正式交付载体。产品仓上的临时工作树与任务分支属于受控面 [Footprint](../theory/agency/footprint.md#surfaces)，收口时经确定性盘点清退。对外推送、提审 PR 与发布跨越共享与公开边界，按 [Approval](../theory/agency/approval.md#gate) 核对
- **版本化记录宿主仓**：承载工作区合同、规格、回执与索引的过程记录载体。宿主仓本地提交归属 [Logbook](../theory/primitive/logbook.md) 持久化，不属外部 Footprint，服从 Mate 分权提交与差异审阅窗口

## Integration

产品仓的局部试错与正式交付遵循以下 Git 规约：

1. 在隔离工作树与任务分支上围绕需求推进局部 Attempt，保持主干检出目录干净
2. 成果进入 Run 阶段准备提审或合入主干前，先基于目标主干执行变基，再按文件级粗粒度将反复试错重整为遵循 Conventional Commits 规范的语义提交
3. 公开仓与产品仓提交前严格甄别凭据、私密环境信息与调试噪声
4. 提审或合入后的追加修复以独立明确的语义提交记录，不与本地试错历史混杂

## Worktree

独立工作树统一放在工作区内、产品仓外的受管容器。按[受控面](../theory/agency/footprint.md#surfaces)原则，以版本库工作树列表和容器目录双向核对，发现仓内建树、合入未退与孤儿残留，不手工维护镜像账本。操作层可选宿主工具或原生 `git worktree`，巡检不依赖宿主工具。巡检提示不等于清退批准，按两类形态分别界定清退时机：

- **单次开发工作树**：服务单个切片或一次性目标。当分支提交已完整合入目标主干且核实无活跃消费方时立即清退，一次性 Task 激进收口并移除工作载体
- **常驻长期工作树**：服务常驻 Task 的长期工作现场。阶段[工作收口](../theory/delivery/closeout.md#levels)时持续合并成果并回收单次临时分支，长期工作树本身保留至 user 明确下达 Task 撤除时彻底清退

## Audit

执行工作树、分支与工程资源清退时，依次完成以下四步现场核查：

1. 核查工作树的独有提交、未提交文件与忽略文件，确认尚具价值的独有产出已转移至正式归属位置
2. 核查实际执行目录与写入出口是否存在由探针、测试替身或临时脚本留下的范围外写入
3. 核查关联服务、端口与共享资源的真实消费方，仅停止专有资源并完整保护共享依赖
4. 分别核实保留价值、正式归属与最终处置三项判断，在有效批准内同时清退工作树、已合入分支与临时材料，并回到环境回读确认实际状态

> 例：离线验证探针因缺失路径配置将二十四个模拟文件写入工作区根目录，仅检查已登记工作树与任务目录导致范围外残留被漏检，见[探针在工作目录留范围外写入](../cases/test-output-outside-task.md)

> 例：确认待清理目录具有保留价值并指派保管人后便宣告完成，导致历史材料滞留现用配置目录且已合入分支仍未删除，见[保留材料误作完成处置](../cases/preservation-is-not-disposition.md)

## Ignore

工作区外层宿主仓作为纯本地留档账本，遵循版本忽略与检索可见性解耦原则，依托 Git 原生两层机制避免复制漂移与工具失明：

- **共享基座层**：由 `sd sync` 经仓库本地 `core.excludesFile` 挂载基座唯一忽略文件，隔离运行态、`/projects/*/*` 嵌套独立子仓、外部只读参照与大体积二进制，放行项目族级入口文档，不做多余隐私拦截且不遮蔽根目录 `rg` 与编辑器对子仓源码的检索
- **工作区极简 `.gitignore`**：仅忽略 Git 与检索工具均不该扫描的易失目录例如 `/worktrees/` 与 `/local/`，以及本工作区特有的补充规则
- **本地禁推与语义留档**：外层宿主仓经仓库本地 `core.hooksPath` 挂载基座唯一 `pre-push` 钩子禁用远端推送，提交按 `task`、`knowledge`、`study`、`workspace` 等语义范围记录，确保任务撤除后仍可作为历史记录检索

> 例：未按职责分层而依赖手工白名单会导致交接文档无法入库且嵌套独立仓库持续污染状态，见[工作区工程卫生规则缺位](../cases/git-hygiene-gap.md)

## Lifecycle

涉及产品仓交付或版本化记录宿主仓收口时，遵循以下有序执行流：

1. 从工作区入口识别目标仓库属于产品仓、公开宿主仓还是私有宿主仓，确定对应甄别与提交口径
2. 核对当前工作树是否存在他人在途未提交改动，精确暂存自身范围以保护他人现场，并核对 user 是否已声明差异审阅窗口
3. 产品仓接入主干前完成变基、文件级粗粒度语义整理与公开安全甄别，合入并确认无消费方后按工作树类型执行四步清退核查
4. 宿主仓在差异审阅窗口结束后由所属 Mate 精确提交本 Task 记录，出现冲突时交由 Firstmate 统一整合，使记录持久化在收口时完整落盘

[Dev](index.md)
