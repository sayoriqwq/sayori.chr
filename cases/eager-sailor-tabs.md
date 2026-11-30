---
title: 已完成切片占据顶栏
description: 串行派发五张切片工单时已有四张已完成标签页留在顶栏。核对无窗派活与退站确认边界时读
assertion: 正式工单需要可续接的独立会话，只有实时对话需要窗口。退站须区分进程已退出与容器已确认窗格空闲
validity: confirmed
---
# Eager Sailor Tabs

## Expected

串行切片各自留下工单与会话，工作区顶栏只保留当前需要交互的入口

## Actual

第五张工单推进时，前四张已完成工单的标签页仍并列在顶栏

## Evidence

建设区 Drift `sailor-eager-tab-and-retire-race` 记录了同一 Task 中连续四个已完成窗口的现场

## Inference

派活预先为每个会话分配窗口，放大了退站时一次占用探测早于容器状态刷新的影响。按[运行形态](../runtime/architecture.md#host)区分会话与窗口，按[委托退站](../runtime/delegation.md#retire)确认空闲，并保留[按需进入](../runtime/station.md#recovery)原会话的入口

[Cases](index.md)
