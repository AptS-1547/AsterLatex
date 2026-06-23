# AsterTypeset

AsterTypeset is a provider-agnostic document co-creation platform for the Aster ecosystem and beyond. It starts with LaTeX, but the platform is designed around pluggable storage providers, workspace adapters, compiler runtimes, embeddable editors, and artifact workflows.

The project is currently in the planning stage. This repository does not yet contain the full Rust + React implementation.

- 中文 README: [README.zh.md](README.zh.md)
- Developer docs: [developer-docs/zh-CN/README.md](developer-docs/zh-CN/README.md)
- Product expectations: [developer-docs/zh-CN/product-expectations.md](developer-docs/zh-CN/product-expectations.md)
- Architecture plan: [developer-docs/zh-CN/architecture.md](developer-docs/zh-CN/architecture.md)
- Repository layout plan: [developer-docs/zh-CN/repository-layout.md](developer-docs/zh-CN/repository-layout.md)

## What is AsterTypeset?

AsterTypeset is not intended to be only an Overleaf clone. The first vertical workflow is a LaTeX project workspace, but the long-term shape is a document workspace runtime:

- open projects from AsterDrive, WOPI containers, Git repositories, WebDAV folders, local storage, or future providers
- edit source documents through web workspaces and embedded editor sessions
- compile or render documents through backends such as TeX Live, Tectonic, Typst, Pandoc, Quarto, or diagram export workers
- manage build artifacts such as PDF, HTML, SVG, PNG, logs, SyncTeX files, and export bundles
- provide environment governance for packages, fonts, external tools, runtime policies, and reproducible builds
- expose embeddable document workspaces for AsterDrive and other host applications

The LaTeX workflow is the first adapter, not the whole platform.

## Design Focus

- **Provider-agnostic workspace core** - storage access should be abstracted behind providers instead of being tied to AsterDrive or WOPI.
- **Project-first document model** - LaTeX, Typst, Quarto, and many diagram workflows are directory/workspace based, not only single-file based.
- **Pluggable runtimes** - TeX Live and Tectonic should be compiler runtime choices, with room for Typst, Pandoc, Quarto, and draw.io export services.
- **Artifact as a first-class object** - generated PDFs, logs, SyncTeX files, previews, exports, and diagnostics should be traceable back to a source snapshot and runtime.
- **Compile agents, not inline shelling out** - expensive or unsafe builds should run in isolated agents instead of inside the user-facing API process.
- **Aster-compatible, not Aster-locked** - AsterDrive should be a first-class provider and host integration, but AsterTypeset should remain usable outside AsterDrive.
- **Environment governance** - package installation, fonts, shell-escape policy, runtime versions, and image digests should be managed as compile environments.
- **Operational clarity** - health checks, queues, retries, audit logs, metrics, and Kubernetes deployment boundaries should be planned from the start.

## Planned Capabilities

### Workspace and Storage

- project workspaces with a root folder, manifest, main file, source files, and generated artifacts
- storage providers for AsterDrive native APIs, WOPI file/container APIs, Git repositories, WebDAV, and local development
- scoped launch sessions for iframe embedding and external host applications
- workspace snapshots for reproducible builds

### LaTeX Adapter

- multi-file LaTeX project workspace
- `main.tex` selection and `.aster-doc.json` manifest support
- TeX Live + `latexmk` runtime
- Tectonic runtime as a modern reproducible option
- PDF preview, build log, diagnostics, and SyncTeX support
- package diagnostics from compile logs such as missing `.sty`, `.cls`, `.bst`, and tool dependencies

### Future Format Adapters

- Typst projects
- Markdown / MDX / Pandoc workflows
- Quarto projects
- Mermaid and diagrams-as-code
- draw.io / diagrams.net source and export workflows
- PDF annotation workspaces
- Office-like workflows through WOPI clients where appropriate

### Compile Environment Management

- environment registry for TeX Live, Tectonic, Typst, Pandoc, and custom images
- package index for TeX Live package-to-file lookup
- environment lockfiles and runtime image digests
- package request workflow for missing packages
- administrator approval flow for risky external tools
- isolated execution policy for shell-escape, network access, CPU, memory, disk, and output size

## Planned Architecture

```text
Browser / Host Application
  - AsterTypeset workspace UI
  - iframe integration from AsterDrive or other hosts
  - editor, preview, diagnostics, environment panels

AsterTypeset Primary
  - REST API and frontend assets
  - workspace/session/provider orchestration
  - runtime and environment registry
  - compile job queue
  - artifact metadata
  - audit, metrics, admin APIs

Storage Providers
  - AsterDrive native provider
  - WOPI file/container provider
  - Git provider
  - WebDAV provider
  - local development provider

Compile Agents
  - pull compile jobs from the primary
  - materialize workspace snapshots
  - run runtimes in sandboxed containers or isolated processes
  - upload artifacts and diagnostics

Runtime Backends
  - TeX Live + latexmk
  - Tectonic
  - Typst
  - Pandoc / Quarto
  - draw.io export service
```

The expected backend implementation style follows AsterForge and AsterDrive:

- Rust backend with Actix Web
- SeaORM migrations and repositories
- service-layer business rules
- explicit route / DTO / OpenAPI boundaries
- React + Vite + TypeScript frontend under `frontend-panel/`
- optional primary / agent node modes
- operations-first runtime configuration, health checks, background tasks, and audit logs

## Planned Repository Layout

The final repository is expected to grow from the AsterForge shape and then add AsterTypeset-specific domains:

```text
src/                         Rust backend
src/api/                     routes, DTOs, OpenAPI registration, middleware
src/services/                workspace, provider, compile, artifact, environment services
src/db/repository/           database access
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
developer-docs/              developer-facing planning and architecture docs
tests/                       integration and behavior tests
```

## Non-Goals for the First Release

- rewriting TeX, LaTeX, Typst, Pandoc, or diagram engines
- implementing a custom LaTeX language server
- replacing mature tools such as TexLab, tex-fmt, Tectonic, or PDF.js
- building a complete Office suite
- requiring AsterDrive as the only storage backend
- allowing arbitrary untrusted shell execution inside compile jobs
- making Kubernetes mandatory for small self-hosted deployments

## Current Planning Status

The project is being specified around these initial milestones:

1. establish the AsterForge-based repository skeleton
2. define workspace, provider, artifact, compile job, and environment data models
3. implement local and AsterDrive/WOPI-backed LaTeX project workspaces
4. add TeX Live compile agents with isolated build execution
5. add PDF/log/Synctex artifacts and diagnostics
6. add environment registry and package diagnostics
7. extend the adapter model to Typst and Markdown-style workflows

