# 项目预期

## 60 秒版本

AsterTypeset 是一个后端无关的文档共建工作区平台，以 LaTeX 为第一个落地场景。它要解决的不是“在浏览器里能不能编译 `.tex`”，而是把文档项目、存储接入、编辑体验、编译运行时、环境治理、构建产物和嵌入式协作整合成一个可长期扩展的平台。

第一版应该让用户可以打开一个 LaTeX 项目目录，选择主文件，编辑源文件，发起隔离编译，查看 PDF 和日志，并把构建产物绑定到源快照。后续再扩展到 Typst、Markdown、Quarto、draw.io、PDF annotation 等工作流。

## 项目定位

AsterTypeset 的定位：

```text
一个 provider-agnostic document workspace platform。
```

中文可以写成：

```text
一个后端无关的文档共建工作区平台。
```

它应该兼容 Aster 生态，但不能被 AsterDrive 绑死：

- AsterDrive 是第一等 storage provider 和宿主集成。
- WOPI 是标准协议接入方式之一。
- Git、WebDAV、本地目录、对象存储或其他系统也应能作为 provider。
- iframe 嵌入是重要入口，但不是唯一使用方式。

## 目标用户

### 第一类：自托管团队

他们需要：

- 私有化保存论文、报告、规格书和研究文档。
- 在团队文件系统、Git 或 AsterDrive 中组织项目。
- 可控地运行 LaTeX/Typst/Pandoc 等工具链。
- 不把文档源码、编译日志和 PDF 交给第三方 SaaS。

### 第二类：AsterDrive 用户

他们需要：

- 在 AsterDrive 文件夹中打开文档项目。
- 用 iframe/plugin 形式进入工作区。
- 让 PDF、日志、导出文件作为 AsterDrive 中可管理的 artifact。
- 复用团队权限、版本、分享、审计和 WOPI 能力。

### 第三类：技术文档/科研用户

他们需要：

- LaTeX、Typst、Markdown、Quarto 等多种文档格式。
- 主文件、引用、图片、模板、字体和包依赖管理。
- 编译错误定位、日志诊断、PDF 预览和 SyncTeX。
- 可复现构建环境，而不是“今天能编译，明天环境变了就坏”。

### 第四类：平台集成方

他们需要：

- 通过 WOPI、iframe launch session 或 provider API 接入。
- 对接自己的存储、权限和项目系统。
- 只使用 AsterTypeset 的编辑/编译/预览能力，而不迁移全部文件系统。

## 核心价值

### 1. 文档工作区平台，而不是单格式编辑器

第一版做 LaTeX，但核心模型要能容纳：

- Typst
- Markdown / MDX
- Quarto
- Pandoc
- draw.io / diagrams.net
- Mermaid
- PDF annotation
- Office/WOPI 类编辑器集成

每种格式只是 adapter，不应该改平台骨架。

### 2. Provider 无关

存储层应抽象成 provider：

- AsterDrive native provider
- WOPI file/container provider
- Git provider
- WebDAV provider
- local development provider

核心服务只依赖 provider 能力：

- stat
- read file
- write file
- list children
- create/delete/rename
- lock/refresh/unlock
- create snapshot
- store artifact

不同 provider 可以暴露不同 capability，UI 和编译链路按能力降级。

### 3. 编译 Agent 隔离执行

LaTeX 和类似工具链不能直接在 primary API 进程里跑。编译可能：

- 卡死
- 消耗 CPU/内存/磁盘
- 读取不该读取的文件
- 生成巨大日志或产物
- 依赖外部工具
- 触发 shell-escape 风险

所以编译必须走：

```text
Primary -> Compile Job Queue -> Compile Agent -> Sandbox Runtime -> Artifacts
```

小规模部署可以把 primary 和 agent 放在同一台机器，但逻辑边界不能混。

### 4. 编译环境治理

包管理页面不应该只是“点一下 `tlmgr install`”。AsterTypeset 要管理的是编译环境：

- TeX Live 年份
- Tectonic bundle
- Typst 版本
- Pandoc/Quarto 版本
- LaTeX 包
- 字体
- 外部工具
- shell-escape 策略
- 网络策略
- 镜像 digest
- lockfile

这样才能做到可复现、可回滚、可审计。

### 5. Artifact 一等对象

所有运行时都会产生 artifact：

- LaTeX -> PDF / log / SyncTeX
- Typst -> PDF / SVG / PNG
- Markdown -> HTML / PDF
- Quarto -> HTML / PDF / slides
- draw.io -> SVG / PNG / PDF
- PDF annotation -> annotation layer / flattened PDF

artifact 应该记录：

- 来源 workspace
- 来源 snapshot
- 运行时 backend
- 编译环境
- 产物类型
- 内容地址
- 大小和 hash
- 诊断状态

不要让各 adapter 自己随便把产物塞进某个目录。

## 第一阶段 MVP

MVP 不追求完整平台，只要把核心链路跑通。

必须包含：

- AsterForge 风格的 Rust + React 项目骨架。
- Workspace 数据模型。
- Local provider。
- AsterDrive 或 WOPI provider 二选一先打通，优先选择更容易验证的那个。
- LaTeX project adapter。
- `.aster-doc.json` manifest。
- `main.tex` 选择。
- TeX Live + `latexmk` compile runtime。
- Compile Agent 逻辑边界。
- 编译任务队列。
- PDF/log artifact。
- 编译日志展示。
- 缺失 `.sty` / `.cls` 基础诊断。
- 基础 admin 页面查看 runtime、agent、job、artifact 状态。

暂不要求：

- 多人实时协作。
- 完整包安装审批流。
- Typst/Markdown/draw.io adapter。
- Kubernetes Operator。
- 大规模 agent autoscaling。
- 完整 WOPI container 兼容矩阵。
- 浏览器内 WASM 编译。

## 第二阶段

第二阶段补平台能力：

- Tectonic runtime。
- TexLab LSP 接入。
- tex-fmt 格式化。
- SyncTeX 正反向跳转。
- WOPI file/container provider。
- AsterDrive native provider。
- workspace snapshot。
- artifact 绑定 snapshot。
- environment registry。
- package index。
- package request workflow。
- compile agent heartbeat、lease、retry、drain。
- Prometheus metrics。

## 第三阶段

第三阶段扩展格式：

- Typst adapter。
- Markdown/Pandoc adapter。
- Quarto adapter。
- draw.io adapter。
- PDF annotation adapter。
- 更完整的 iframe host SDK。
- 多人协作和评论。
- PDF diff / artifact comparison。
- Kubernetes autoscaling 编译池。

## 成功指标

MVP 成功标准：

- 一个多文件 LaTeX 项目可以从 provider 打开、编辑、保存、编译和预览。
- 编译不在 primary 进程中执行。
- 编译产物可追溯到 workspace、snapshot/job 和 runtime。
- 缺包错误能被解析成用户能理解的诊断。
- compile agent crash 后任务能进入可重试状态。
- primary 重启不会丢失已提交任务。
- README 和 developer-docs 能清楚解释项目边界，别人不会把它误读成 Overleaf clone。

## 明确不做

- 不重写 TeX/LaTeX 引擎。
- 不自研完整 LaTeX LSP。
- 不替代 Tectonic、TexLab、tex-fmt、PDF.js。
- 不做只能服务 AsterDrive 的附属插件。
- 不把 WOPI 当成唯一文档模型。
- 不允许用户随意打开 shell-escape。
- 不要求所有部署都必须上 Kubernetes。

## 主要风险

| 风险 | 影响 | 缓解 |
| --- | --- | --- |
| 抽象过早过大 | MVP 做不出来 | 第一阶段只落地 LaTeX + 一个 provider + 一个 runtime |
| 直接在 API 进程编译 | 安全和稳定性差 | 强制 compile agent 边界 |
| 包管理变成在线乱装 | 环境不可复现 | 管环境，不管临时容器；引入 environment registry 和 lock |
| WOPI 目录兼容性不一致 | 多文件项目体验不稳 | provider capability detection，并保留 native provider |
| LaTeX 安全边界被低估 | 服务器风险 | 默认禁 shell-escape、无网络、资源限制、沙箱 |
| 过早做协作 | 平台地基没稳 | MVP 只做 lock/save，不做 CRDT |

