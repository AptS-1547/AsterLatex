# 架构设计

## 60 秒版本

AsterTypeset 采用 primary + compile agent 架构。Primary 负责用户入口、工作区、provider 编排、任务调度、环境注册表、artifact 元数据和管理 API；Compile Agent 负责拉取编译任务、物化源文件快照、在隔离运行时中执行编译、回传 artifact 和 diagnostics。

小型部署可以把 primary 和 agent 跑在同一台机器或同一个 Compose 里；生产部署可以把 agent 池放到 Kubernetes，根据队列压力扩缩容。

## 核心组件

```mermaid
flowchart TB
  Browser["Browser / Host App"]
  Embed["iframe Host<br/>AsterDrive / External App"]

  subgraph Primary["AsterTypeset Primary"]
    Frontend["Frontend Assets"]
    Api["REST API / Session API"]
    WorkspaceSvc["Workspace Service"]
    ProviderSvc["Provider Service"]
    RuntimeSvc["Runtime Registry"]
    EnvSvc["Environment Service"]
    QueueSvc["Compile Job Queue"]
    ArtifactSvc["Artifact Service"]
    AdminSvc["Admin / Audit / Metrics"]
  end

  subgraph StorageProviders["Storage Providers"]
    AsterDrive["AsterDrive Native"]
    Wopi["WOPI File / Container"]
    Git["Git"]
    WebDav["WebDAV"]
    Local["Local"]
  end

  subgraph Data["Metadata / Cache / Queue"]
    Db["Database"]
    Redis["Redis / Queue Backend"]
    ObjectStore["Artifact Object Store"]
  end

  subgraph Agents["Compile Agent Pool"]
    AgentA["Agent"]
    AgentB["Agent"]
    Sandbox["Sandbox Runtime<br/>container / process isolation"]
  end

  Browser --> Frontend
  Embed --> Frontend
  Frontend --> Api
  Api --> WorkspaceSvc
  WorkspaceSvc --> ProviderSvc
  ProviderSvc --> AsterDrive
  ProviderSvc --> Wopi
  ProviderSvc --> Git
  ProviderSvc --> WebDav
  ProviderSvc --> Local
  WorkspaceSvc --> Db
  RuntimeSvc --> Db
  EnvSvc --> Db
  QueueSvc --> Db
  QueueSvc --> Redis
  ArtifactSvc --> ObjectStore
  AgentA --> QueueSvc
  AgentB --> QueueSvc
  AgentA --> Sandbox
  AgentB --> Sandbox
  Sandbox --> ArtifactSvc
```

## Runtime Modes

### Primary

Primary 是用户入口，负责：

- 服务 React 前端静态资源。
- 注册 `/api/v1/*`。
- 创建和校验 launch session。
- 管理 workspace、provider、manifest、snapshot。
- 创建 compile job。
- 维护 runtime backend 和 compile environment registry。
- 管理 artifact 元数据。
- 提供 admin API、audit logs、metrics 和 health checks。
- 调度后台清理任务。

Primary 不直接执行 LaTeX、Typst、Pandoc 等不可信构建。

### Agent

Agent 是编译工作节点，负责：

- 向 primary 注册能力。
- 拉取或接收 compile job。
- 创建本地临时工作目录。
- 从 snapshot 或 provider 物化项目文件。
- 选择 runtime backend。
- 在沙箱中执行编译。
- 限制 CPU、内存、磁盘、网络、执行时间和输出大小。
- 上传 PDF/log/SyncTeX 等 artifact。
- 回传 diagnostics。
- heartbeat、drain、优雅退出和失败重试。

Agent 不服务普通用户页面，不持有全局管理权限，不应能越权读取 provider 中不属于当前任务的文件。

## 请求流

### 打开工作区

```text
Host / Browser
  -> POST /api/v1/launch-sessions
  -> Primary 校验 provider token / user session
  -> 创建 scoped workspace session
  -> 返回 workspace URL
  -> Frontend 读取 workspace manifest
  -> ProviderService 按 capability 拉取文件树
```

Launch session 必须是短期、窄权限的，不能直接复用用户全局 token。

### 保存文件

```text
Editor
  -> PUT /api/v1/workspaces/{id}/files/{path}
  -> WorkspaceService 校验 session 和 provider capability
  -> ProviderService writeFile
  -> 必要时 provider lock / refreshLock
  -> 记录 audit / change event
```

如果 provider 支持锁：

- 编辑前 acquire lock。
- 自动保存时带 lock token。
- 后台 refresh lock。
- 关闭或超时 unlock。

如果 provider 不支持锁，UI 要显示弱一致性状态。

### 编译任务

```text
User clicks Compile
  -> POST /api/v1/workspaces/{id}/compile-jobs
  -> Primary 创建 workspace snapshot
  -> 写入 compile_jobs
  -> Queue 发布任务
  -> Agent claim job
  -> Agent materialize snapshot
  -> Sandbox run runtime
  -> Agent upload artifacts
  -> Primary 更新 job status 和 diagnostics
  -> Frontend 刷新 PDF/log
```

编译应以 snapshot 为输入，而不是直接读取正在变化的当前目录。

### Artifact 流

```text
Runtime output
  -> Agent 收集文件
  -> ArtifactService 保存对象
  -> artifact 绑定 workspace_id / snapshot_id / job_id / runtime
  -> Frontend 根据 artifact role 显示预览或日志
```

artifact 不应污染用户源文件目录。需要显式导出时，再由用户选择写回 provider。

## 核心数据模型

### Workspace

```text
workspaces
  id
  name
  kind
  provider_type
  provider_root_ref
  main_entry_ref
  manifest_path
  owner_subject
  created_at
  updated_at
```

`kind` 第一阶段是 `latex`，后续扩展 `typst`、`markdown`、`quarto`、`drawio` 等。

### Provider Connection

```text
provider_connections
  id
  provider_type
  display_name
  config_json
  capability_json
  auth_mode
  created_at
  updated_at
```

provider capability 影响 UI 和后端路径：

- can_list_tree
- can_write_files
- can_lock
- can_create_snapshot
- can_store_artifacts
- can_create_files
- can_delete_entries

### Workspace Snapshot

```text
workspace_snapshots
  id
  workspace_id
  provider_snapshot_ref
  manifest_hash
  source_hash
  created_by
  created_at
```

provider 支持原生 snapshot 时保存 provider ref；不支持时可保存 bundle 或 materialized object。

### Compile Job

```text
compile_jobs
  id
  workspace_id
  snapshot_id
  requested_by
  status
  runtime_backend
  environment_id
  main_file
  priority
  agent_id
  lease_token
  lease_expires_at
  created_at
  started_at
  finished_at
```

状态建议：

```text
queued
claimed
materializing
running
uploading_artifacts
succeeded
failed
cancelled
retry_wait
expired
```

### Artifact

```text
artifacts
  id
  workspace_id
  snapshot_id
  job_id
  kind
  role
  content_type
  object_ref
  size
  sha256
  produced_by
  created_at
```

`kind` 示例：

- pdf
- log
- synctex
- html
- svg
- png
- diagnostic_json
- export_zip

`role` 示例：

- preview
- build_log
- diagnostic
- export
- publishable

### Environment

```text
compile_environments
  id
  name
  runtime_family
  image_ref
  image_digest
  policy_json
  package_index_ref
  status
  created_at
  updated_at
```

`runtime_family` 示例：

- texlive
- tectonic
- typst
- pandoc
- quarto
- drawio

### Agent

```text
compile_agents
  id
  name
  mode
  version
  capabilities_json
  status
  last_heartbeat_at
  drain_requested_at
  created_at
  updated_at
```

agent capability 示例：

- runtimes: `texlive-latexmk`, `tectonic`
- environment ids
- max concurrent jobs
- sandbox type
- k8s node labels

## Storage Provider 抽象

核心接口：

```text
stat(ref)
read_file(ref)
write_file(ref, content, options)
list_children(ref)
create_file(parent_ref, name, content)
create_folder(parent_ref, name)
delete_entry(ref)
rename_entry(ref, new_name)
lock(ref)
refresh_lock(lock)
unlock(lock)
create_snapshot(root_ref)
read_snapshot(snapshot_ref)
store_artifact(ref, artifact)
```

不同 provider 不必全部实现。Primary 要用 capability 决定可用功能。

### AsterDrive Native Provider

适合最完整体验：

- 文件树
- 权限
- team workspace
- version
- snapshot
- artifact 存储
- audit
- share

### WOPI Provider

适合标准协议接入：

- WOPI file 适合单文件。
- WOPI container 适合目录，但要做 capability detection。
- WOPI 主流生态偏 file-centric，不能让 LaTeX project 模型被 WOPI 限死。

### Git Provider

适合技术文档和论文仓库：

- clone/checkout
- branch/ref
- commit/diff
- CI-like compile

MVP 可以先不做提交回写，只做只读或简单写回。

### WebDAV Provider

适合兼容存储：

- list/read/write
- lock 支持视服务端而定
- snapshot 通常较弱

### Local Provider

适合开发和单机部署：

- 本地目录作为 workspace root。
- 不应直接暴露任意系统路径给远程用户。

## Format Adapter 抽象

每个 adapter 负责：

- 识别 workspace kind。
- 读取 manifest。
- 决定 main file。
- 提供编辑器能力声明。
- 决定默认 runtime backend。
- 把 runtime diagnostics 转成统一 diagnostics。
- 定义 artifact roles。

第一阶段：

```text
latex adapter
```

后续：

```text
typst adapter
markdown adapter
quarto adapter
drawio adapter
pdf annotation adapter
```

## Runtime Backend 抽象

Runtime backend 只关心：

- 输入 snapshot。
- manifest。
- environment。
- 构建参数。
- 输出 artifacts 和 diagnostics。

接口概念：

```text
prepare()
run()
collect_artifacts()
parse_diagnostics()
cleanup()
```

### TeX Live + latexmk

第一阶段主 runtime：

- 兼容性最好。
- 适合中文、学校模板、期刊模板、复杂 BibTeX/Biber。
- 镜像较大。
- 需要环境治理。

### Tectonic

第二 runtime：

- 更现代。
- 依赖 bundle 和可复现体验更好。
- 对老模板兼容性可能不如完整 TeX Live。

### Typst / Pandoc / Quarto / draw.io

后续通过同一 runtime backend 模型接入。

## Compile Agent 设计

### Agent Claim

Agent 拉任务时必须带能力过滤：

```text
runtime_backend in agent.capabilities
environment_id available
job priority allowed
workspace policy allowed
```

Claim 需要 lease token，避免多个 agent 同时执行同一任务。

### Heartbeat

运行中 agent 定期更新：

- job progress
- current phase
- stdout/stderr tail
- resource usage
- lease expiration

Primary 发现 lease 过期时，将任务转入 retry 或 failed，不能让旧 agent 覆盖新状态。

### Drain

Agent 下线前：

- 停止 claim 新任务。
- 等当前任务完成，或按策略取消。
- 上传已生成 diagnostics。
- 标记为 drained。

### Sandbox

优先顺序：

```text
Kubernetes Job / Pod sandbox
container runtime with cgroups
nsjail / bubblewrap / firecracker / gVisor
local process sandbox for trusted dev only
```

默认策略：

- 禁 shell-escape。
- 禁网络。
- 限制 CPU。
- 限制内存。
- 限制临时目录大小。
- 限制日志大小。
- 限制 artifact 大小。
- 超时 kill。
- 编译目录一次性创建，用完清理。

## Kubernetes 部署设计

Kubernetes 不是小型部署的硬要求，但生产编译池很适合 K8s。

### 基础形态

```text
Deployment: astertypeset-primary
Deployment: astertypeset-agent
Stateful/Managed: PostgreSQL
Stateful/Managed: Redis
Object Store: S3/MinIO
Ingress: HTTPS
```

### Agent 池

Agent 可以两种模式：

1. 长驻 agent pod。
2. Primary 为每个 job 创建 Kubernetes Job。

长驻 agent 优点：

- 延迟低。
- 容易复用镜像缓存。
- 易做 heartbeat。

Kubernetes Job 优点：

- 隔离更强。
- 资源生命周期清楚。
- 失败状态更容易清理。

建议路线：

```text
MVP: 长驻 agent
生产增强: 支持 Kubernetes Job runtime
```

### Autoscaling

扩缩容指标：

- queued jobs
- oldest queued duration
- average compile duration
- agent CPU/memory
- runtime family queue length

不同 runtime 建议分池：

- texlive-heavy
- tectonic-light
- typst-fast
- external-tools-restricted

不要让需要 shell-escape 或外部工具的任务和普通任务混在同一个宽权限池。

### Network Policy

Agent 默认不能访问公网。允许访问：

- primary API
- artifact object store
- package mirror，仅限受控环境构建阶段
- provider callback，仅当任务确实需要并由策略允许

编译执行阶段默认无网络。

### Volumes

Agent 需要：

- read-only runtime image
- writable temp workspace
- optional package cache
- no hostPath by default

临时 workspace 应该随任务结束删除。

## Docker / Compose 部署设计

小型部署可以：

```text
primary + agent + sqlite + local artifact store
```

或：

```text
primary + agent + postgres + redis + minio
```

Compose 中 agent 使用同一 image 的不同 start mode：

```text
ASTER__SERVER__START_MODE=primary
ASTER__SERVER__START_MODE=agent
```

这延续 AsterDrive primary/follower 的思路，但 AsterTypeset 的第二角色应命名为 agent，不叫 follower。Follower 在 AsterDrive 里是存储节点；这里是编译节点，混用会误导。

## 安全边界

### Token

- 用户登录 token 不给 agent。
- launch session token 短期有效。
- provider token 按 workspace 范围签发。
- compile agent 只拿 job-scoped token。
- artifact 上传 token 只允许写当前 job 的 artifact。

### 文件系统

- Agent 不挂载 primary 数据目录。
- Agent 不读任意 host path。
- Provider 文件通过 snapshot/bundle/job token 获取。
- 编译目录只包含当前任务源文件。

### 外部工具

默认禁：

- shell-escape
- pythontex
- 任意命令执行
- 网络下载

高风险工具必须进入单独 environment：

- minted / pygments
- gnuplottex
- asymptote
- pythontex
- 自定义 filter

### 审计

这些事件必须审计：

- workspace 创建/删除
- provider connection 创建/修改
- compile job 创建/取消/重试
- environment 创建/发布/回滚
- package request 审批
- 高风险 runtime policy 开启
- artifact 导出或写回 provider

## Open Questions

这些问题暂不拍死，等 MVP 设计时再收敛：

- MVP 第一 provider 是 AsterDrive native 还是 WOPI container。
- 编译队列先用数据库 claim 还是 Redis/BullMQ 风格队列。
- Artifact 首版直接使用 local object store 还是接 AsterDrive。
- `.aster-doc.json` schema 是否放公共版本号和 JSON Schema。
- Agent 是否在第一版支持 Kubernetes Job，还是先只做长驻 agent。
- TexLab 是 agent 内运行、primary 内运行，还是独立 LSP service。

