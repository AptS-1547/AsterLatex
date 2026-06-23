# AsterTypeset 开发者文档

这里存放 AsterTypeset 的开发者向规划和架构文档。当前阶段只写中文文档，等架构稳定后再补英文版本。

`docs/` 暂时不写。它以后应该放面向部署者和普通用户的使用手册；当前这些内容还属于产品和实现规划，放进 `developer-docs/` 更干净。

## 入口

- [项目预期](./product-expectations.md)
- [架构设计](./architecture.md)
- [代码排布计划](./repository-layout.md)

## 当前状态

AsterTypeset 目前是规划期项目，仓库还没有铺完整的 AsterForge 代码骨架。本文档描述的是目标形态和第一阶段落地计划，不代表当前仓库已经实现。

## 基本判断

AsterTypeset 不应该被写成单纯的 LaTeX 编辑器，也不应该被写成只能服务 AsterDrive 的插件。正确边界是：

```text
AsterTypeset = 文档共建工作区平台
LaTeX adapter = 第一个落地场景
AsterDrive provider = 第一等集成对象之一
WOPI provider = 标准协议接入方式之一
Compile Agent = 隔离执行各种文档运行时的工作节点
```

这意味着项目核心要先稳定这些抽象：

- workspace
- storage provider
- format adapter
- runtime backend
- compile environment
- artifact
- launch session
- diagnostics

后面接 Typst、Markdown、Quarto、draw.io、PDF annotation 或 Office/WOPI，才不会变成每个格式一套孤岛。

