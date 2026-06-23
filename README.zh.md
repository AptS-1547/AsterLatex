# AsterTypeset

AsterTypeset 是面向 Aster 生态以及更多场景的后端无关文档共建平台。它以 LaTeX 为第一个落地场景，但平台本身围绕可插拔存储、工作区适配器、编译运行时、可嵌入编辑器和构建产物工作流设计。

当前仓库仍处于规划阶段，还没有完整的 Rust + React 实现。

- English README: [README.md](README.md)
- 开发者文档: [developer-docs/zh-CN/README.md](developer-docs/zh-CN/README.md)
- 项目预期: [developer-docs/zh-CN/product-expectations.md](developer-docs/zh-CN/product-expectations.md)
- 架构设计: [developer-docs/zh-CN/architecture.md](developer-docs/zh-CN/architecture.md)
- 代码排布计划: [developer-docs/zh-CN/repository-layout.md](developer-docs/zh-CN/repository-layout.md)

## AsterTypeset 是什么？

AsterTypeset 不打算只做一个 Overleaf clone。第一条垂直工作流是 LaTeX 项目工作区，但长期目标是一个文档工作区运行平台：

- 从 AsterDrive、WOPI 容器、Git 仓库、WebDAV 目录、本地存储或未来 provider 打开项目
- 通过 Web 工作区和嵌入式编辑会话编辑源文档
- 通过 TeX Live、Tectonic、Typst、Pandoc、Quarto、图表导出 worker 等后端编译或渲染文档
- 管理 PDF、HTML、SVG、PNG、日志、SyncTeX、导出包等构建产物
- 管理包、字体、外部工具、运行时策略和可复现构建环境
- 为 AsterDrive 和其他宿主应用提供可嵌入文档工作区

LaTeX 是第一个 adapter，不是整个平台。

## 设计重点

- **后端无关的工作区核心** - 文件访问通过 provider 抽象，不把核心绑死在 AsterDrive 或 WOPI 上。
- **项目优先的文档模型** - LaTeX、Typst、Quarto 和很多图表工作流都是目录/工作区模型，不只是单文件模型。
- **可插拔运行时** - TeX Live 和 Tectonic 都只是编译运行时选择，后续要能接 Typst、Pandoc、Quarto 和 draw.io 导出服务。
- **构建产物一等对象** - PDF、日志、SyncTeX、预览、导出文件和诊断信息都要能追溯到源快照和运行时环境。
- **编译 Agent，而不是 API 进程里直接跑命令** - 昂贵或不安全的构建任务要在隔离 agent 里执行。
- **兼容 Aster，但不锁死 Aster** - AsterDrive 是第一等 provider 和宿主集成，但 AsterTypeset 不能只能服务 AsterDrive。
- **环境治理** - 包安装、字体、shell-escape 策略、运行时版本和镜像 digest 要作为编译环境管理。
- **运维可见性** - 健康检查、队列、重试、审计日志、指标和 Kubernetes 部署边界从一开始就要规划。

## 计划能力

### 工作区与存储

- 带 root folder、manifest、main file、源文件和构建产物的项目工作区
- AsterDrive 原生 API、WOPI file/container、Git、WebDAV、本地开发 provider
- iframe 嵌入和外部宿主应用使用的 scoped launch session
- 用于可复现构建的 workspace snapshot

### LaTeX Adapter

- 多文件 LaTeX 项目工作区
- `main.tex` 选择和 `.aster-doc.json` manifest
- TeX Live + `latexmk` 运行时
- Tectonic 作为现代、可复现的运行时选项
- PDF 预览、构建日志、诊断和 SyncTeX
- 从编译日志诊断缺失的 `.sty`、`.cls`、`.bst` 和外部工具依赖

### 后续 Format Adapter

- Typst 项目
- Markdown / MDX / Pandoc 工作流
- Quarto 项目
- Mermaid 和 diagrams-as-code
- draw.io / diagrams.net 源文件和导出工作流
- PDF 批注工作区
- 适合的场景下通过 WOPI client 接 Office 类工作流

### 编译环境管理

- TeX Live、Tectonic、Typst、Pandoc、自定义镜像的环境注册表
- TeX Live 包到文件的 package index
- 环境 lockfile 和运行时镜像 digest
- 缺包请求工作流
- 高风险外部工具的管理员审批
- shell-escape、网络、CPU、内存、磁盘、输出大小的隔离执行策略

## 计划架构

```text
Browser / Host Application
  - AsterTypeset workspace UI
  - AsterDrive 或其他宿主应用 iframe 集成
  - editor / preview / diagnostics / environment panels

AsterTypeset Primary
  - REST API 和前端静态资源
  - workspace/session/provider 编排
  - runtime 与 environment registry
  - compile job queue
  - artifact metadata
  - audit / metrics / admin APIs

Storage Providers
  - AsterDrive native provider
  - WOPI file/container provider
  - Git provider
  - WebDAV provider
  - local development provider

Compile Agents
  - 从 primary 拉取编译任务
  - 物化 workspace snapshot
  - 在沙箱容器或隔离进程中运行 runtime
  - 回传 artifact 和 diagnostics

Runtime Backends
  - TeX Live + latexmk
  - Tectonic
  - Typst
  - Pandoc / Quarto
  - draw.io export service
```

后端实现风格计划沿用 AsterForge 和 AsterDrive：

- Rust backend + Actix Web
- SeaORM migration 和 repository
- service layer 承载业务规则
- route / DTO / OpenAPI 边界明确
- `frontend-panel/` 下的 React + Vite + TypeScript 前端
- 可选 primary / agent node mode
- 运行时配置、健康检查、后台任务和审计日志优先

## 计划代码排布

最终仓库预计从 AsterForge 的形状生长，然后增加 AsterTypeset 自己的领域模块：

```text
src/                         Rust 后端
src/api/                     routes, DTOs, OpenAPI registration, middleware
src/services/                workspace, provider, compile, artifact, environment services
src/db/repository/           数据库访问
src/entities/                SeaORM entities
src/runtime/                 startup, shutdown, background loops, node modes
src/providers/               storage provider implementations
src/compile/                 job orchestration, runtime adapters, diagnostics
src/artifacts/               artifact storage and metadata helpers
src/environment/             compile environment registry and package index
src/types/                   shared domain enums and stored types
src/utils/                   shared utilities
migration/                   SeaORM migration crate
api-docs-macros/             OpenAPI helper macro crate
frontend-panel/              React workspace and admin UI
developer-docs/              开发者向规划和架构文档
tests/                       integration and behavior tests
```

## 第一版不做什么

- 不重写 TeX、LaTeX、Typst、Pandoc 或图表引擎
- 不自研完整 LaTeX language server
- 不替代 TexLab、tex-fmt、Tectonic、PDF.js 这些成熟工具
- 不做完整 Office 套件
- 不要求 AsterDrive 是唯一存储后端
- 不允许编译任务随意执行不可信 shell 命令
- 不把 Kubernetes 作为小型自托管部署的强制要求

## 当前规划状态

项目按这些初始里程碑推进：

1. 建立基于 AsterForge 的仓库骨架
2. 定义 workspace、provider、artifact、compile job 和 environment 数据模型
3. 实现 local 与 AsterDrive/WOPI backed 的 LaTeX 项目工作区
4. 增加带隔离执行的 TeX Live 编译 Agent
5. 增加 PDF/log/SyncTeX artifact 与 diagnostics
6. 增加 environment registry 和 package diagnostics
7. 将 adapter 模型扩展到 Typst 与 Markdown 类工作流

