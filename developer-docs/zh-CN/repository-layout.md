# 代码排布计划

## 总体原则

AsterTypeset 应从 AsterForge 的骨架长出来，像 AsterDrive 那样把产品领域模块加到清晰边界里。不要一开始就做一个和 AsterForge 风格完全不同的新框架。

参考关系：

```text
AsterForge
  -> 通用 Rust + React 服务骨架

AsterDrive
  -> 在 AsterForge 上长出 file/storage/WebDAV/WOPI/follower 领域

AsterTypeset
  -> 在 AsterForge 上长出 workspace/provider/compile/artifact/environment/agent 领域
```

## 目标根目录

```text
.
├── Cargo.toml
├── Cargo.lock
├── rust-toolchain.toml
├── Dockerfile
├── docker-compose.yml
├── config.example.toml
├── README.md
├── README.zh.md
├── api-docs-macros/
├── migration/
├── src/
├── frontend-panel/
├── developer-docs/
├── tests/
└── scripts/
```

暂时不写 `docs/`。等用户文档和部署文档成型后再加。

## 后端目录

基础目录沿用 AsterForge：

```text
src/
├── api/
├── cache/
├── config/
├── db/
├── entities/
├── runtime/
├── services/
├── types/
└── utils/
```

AsterTypeset 领域建议增加：

```text
src/
├── providers/
├── compile/
├── artifacts/
├── environment/
└── collaboration/
```

`collaboration/` 可以后置，不进 MVP 也行。

## API 层

沿用：

```text
src/api/
├── dto/
├── middleware/
├── routes/
├── openapi.rs
├── primary.rs
└── agent.rs
```

计划 routes：

```text
src/api/routes/
├── workspaces.rs
├── workspace_files.rs
├── launch_sessions.rs
├── providers.rs
├── compile_jobs.rs
├── artifacts.rs
├── environments.rs
├── agents.rs
├── admin/
└── health.rs
```

规则：

- Handler 只做 HTTP 输入输出和鉴权适配。
- 业务规则进 `src/services/**`。
- 公开错误使用稳定 `AsterErrorCode`。
- API contract 改动同步 OpenAPI 和前端生成类型。

## Services 层

建议：

```text
src/services/
├── workspace_service/
├── provider_service/
├── launch_session_service/
├── compile_job_service/
├── artifact_service/
├── environment_service/
├── package_index_service/
├── agent_service/
├── diagnostics_service/
├── audit_service/
├── task_service/
└── config_service/
```

### workspace_service

负责：

- workspace 创建、读取、更新、删除。
- manifest 解析。
- main file 选择。
- adapter 分发。
- workspace capability 汇总。

### provider_service

负责：

- provider connection 管理。
- provider capability detection。
- provider token/session 换取。
- 对外提供统一 file tree/read/write/snapshot 接口。

具体 provider 实现不直接散落在 service 里。

### compile_job_service

负责：

- 创建 job。
- 选择 runtime/backend/environment。
- 创建 snapshot。
- 入队。
- claim/heartbeat/finish/retry/cancel。
- job presentation。

### artifact_service

负责：

- artifact 元数据。
- object store 写入/读取。
- artifact 权限。
- artifact 与 snapshot/job/runtime/environment 的绑定。
- export/write-back provider 流程。

### environment_service

负责：

- runtime environment registry。
- image digest。
- policy。
- package list。
- environment lock。
- environment publish/rollback。

### package_index_service

负责：

- `xxx.sty` -> TeX Live package 映射。
- `xxx.cls` / `xxx.bst` 诊断。
- 缺包候选。
- package request。

MVP 可以先只实现日志正则诊断，不急着完整索引。

### agent_service

负责：

- agent 注册。
- capability 更新。
- heartbeat。
- drain。
- agent/job 关联。
- admin 可见状态。

## Provider 模块

建议：

```text
src/providers/
├── mod.rs
├── traits.rs
├── capability.rs
├── refs.rs
├── local/
├── asterdrive/
├── wopi/
├── git/
└── webdav/
```

MVP：

- `local/`
- `asterdrive/` 或 `wopi/` 二选一

不要让 provider 直接操作数据库业务表。provider 只负责对外部存储系统的协议适配。

## Compile 模块

建议：

```text
src/compile/
├── mod.rs
├── job.rs
├── queue.rs
├── agent.rs
├── sandbox.rs
├── diagnostics.rs
├── runtime/
│   ├── mod.rs
│   ├── texlive.rs
│   ├── tectonic.rs
│   ├── typst.rs
│   ├── pandoc.rs
│   └── drawio.rs
└── materialize.rs
```

MVP：

- `texlive.rs`
- `materialize.rs`
- `diagnostics.rs`
- `agent.rs`

Tectonic 第二阶段接。

## Artifacts 模块

建议：

```text
src/artifacts/
├── mod.rs
├── model.rs
├── store.rs
├── local_store.rs
├── object_store.rs
└── presentation.rs
```

artifact store 不等同 provider。Provider 是源文件来源；artifact store 是编译产物存储。某些部署可以让 artifact 最终写回 provider，但核心模型要分开。

## Environment 模块

建议：

```text
src/environment/
├── mod.rs
├── registry.rs
├── policy.rs
├── lockfile.rs
├── package_index.rs
├── package_request.rs
└── image_builder.rs
```

MVP 不需要 `image_builder.rs` 真正构建镜像，但数据模型要留位置。

## Runtime Startup

沿用 AsterForge/AsterDrive 风格：

```text
src/runtime/
├── startup/
│   ├── common.rs
│   ├── primary.rs
│   ├── agent.rs
│   └── mod.rs
├── shutdown.rs
├── tasks.rs
└── state.rs
```

node mode：

```toml
[server]
start_mode = "primary" # primary | agent
```

不要叫 follower。AsterDrive 的 follower 是远程存储节点；AsterTypeset 的第二角色是编译 agent。

## 数据库和 Migration

沿用：

```text
migration/
src/entities/
src/db/repository/
```

计划实体：

```text
workspace
workspace_session
workspace_snapshot
provider_connection
provider_credential
compile_job
compile_agent
artifact
compile_environment
environment_package
package_request
diagnostic
```

repository 建议按领域拆：

```text
src/db/repository/
├── workspace_repository.rs
├── provider_repository.rs
├── compile_job_repository.rs
├── artifact_repository.rs
├── environment_repository.rs
├── agent_repository.rs
└── diagnostic_repository.rs
```

## 前端目录

沿用 AsterForge/AsterDrive：

```text
frontend-panel/src/
├── components/
├── config/
├── hooks/
├── lib/
├── pages/
├── router/
├── services/
├── stores/
├── types/
└── utils/
```

AsterTypeset 建议：

```text
frontend-panel/src/components/
├── workspace/
├── editor/
├── preview/
├── diagnostics/
├── environment/
├── artifacts/
├── agents/
└── admin/
```

页面：

```text
frontend-panel/src/pages/
├── workspace/
├── launch/
├── admin/
│   ├── environments/
│   ├── agents/
│   ├── compile-jobs/
│   ├── providers/
│   └── artifacts/
└── settings/
```

services：

```text
frontend-panel/src/services/
├── workspaceService.ts
├── providerService.ts
├── compileJobService.ts
├── artifactService.ts
├── environmentService.ts
├── agentService.ts
└── launchSessionService.ts
```

## 前端工作区 UI

第一版 workspace 页面建议三栏：

```text
Left: file tree / project settings
Center: editor
Right: PDF preview
Bottom: diagnostics / build log / artifacts
Top: runtime selector / compile button / status
```

不要做 marketing-style 首页。打开项目就是工作区。

## 测试排布

沿用：

```text
tests/
├── common/
├── test_workspaces.rs
├── test_providers.rs
├── test_compile_jobs.rs
├── test_artifacts.rs
├── test_environments.rs
└── test_agents.rs
```

关键行为必须测：

- provider capability 降级。
- compile job claim fence。
- agent heartbeat 过期。
- failed job retry。
- artifact 绑定 job/snapshot。
- missing package diagnostics。
- 禁 shell-escape 默认策略。
- primary shutdown 不丢 queued job。

前端：

```text
frontend-panel/e2e/
├── workspace.spec.ts
├── compile.spec.ts
├── environments.spec.ts
├── artifacts.spec.ts
└── agents.spec.ts
```

## 与 AsterForge 的继承关系

直接保留：

- auth
- runtime config
- audit
- task foundation
- mail
- cache
- metrics
- OpenAPI
- embedded frontend assets
- admin shell
- health checks
- CLI foundation

需要新增：

- provider abstraction
- workspace model
- compile job model
- compile agent runtime
- artifact store
- environment registry
- package diagnostics
- workspace frontend

## 与 AsterDrive 的关系

可以借鉴：

- primary/follower 的 node mode 拆分方式。
- remote node enrollment 的思路。
- WOPI session/token/lock 经验。
- storage policy、provider capability 和 admin 可见性。
- task/audit/admin 页面模式。

不要照搬：

- 文件存储核心。
- follower 命名。
- AsterDrive 专属 workspace/team/file 数据模型。
- 把所有文件能力都内置进 AsterTypeset。

AsterTypeset 需要 provider 抽象；AsterDrive 是 provider，不是地基。

