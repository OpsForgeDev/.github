# OpsForge

### Engineering infrastructure. With AI. Under your control.

OpsForge is an AI-assisted infrastructure engineering platform. It helps developers and teams build, validate, secure and manage infrastructure through controlled workflows, using the AI assistants they already work with.

AI can inspect, analyze and propose. A person decides what runs.

## What is OpsForge?

OpsForge is a local engine that sits between an AI assistant and your infrastructure tooling. It covers the infrastructure engineering lifecycle rather than code generation alone:

- Project inspection and analysis
- Planning and change proposals
- Infrastructure configuration changes
- Security and policy validation
- Controlled execution, gated by human approval
- A local, tamper-evident audit trail

## Our Principles

**Local-first**

The core platform runs on your machine. There is no mandatory OpsForge cloud service, and projects, credentials and infrastructure state stay under your control.

**Bring Your Own AI**

OpsForge works with the assistants and subscriptions you already have. It does not need its own AI API subscription.

**Human authorization**

Operations that change files or infrastructure require explicit approval from a person, given in their own terminal. An assistant cannot approve its own actions.

**Security by design**

Repositories, infrastructure definitions and generated commands are treated as untrusted input. Unclassified operations are denied by default.

**Infrastructure agnostic**

One engine and one approval model across multiple infrastructure technologies, added through modular adapters.

## Progress

OpsForge has not been released yet. Everything below is in development, built and tested in private repositories, and not yet available to download.

**Engine and safety model**

- Every operation is classified by the engine itself, never by the assistant's description of it, and checked against a default-deny policy.
- Approval happens outside the assistant, is bound to the exact operation and target, and rejects tampered or replayed approvals.
- File changes go through change proposals with path boundaries and preconditions, so a stale or out-of-project change is refused.
- A local audit log that is hash-chained and redacts sensitive values before writing.
- Named environments per project, with production targets marked and handled separately.
- Approval with a hardware security key is in progress.

**Assistant integrations**

- A local MCP server over stdio, with no network service.
- Claude Code and GitHub Copilot CLI integrations on the same authorization path.

**Infrastructure adapters**

- Terraform and OpenTofu, including static analysis of HCL.
- Docker, Kubernetes and Ansible.

**Tooling around the engine**

- A local protocol that other tools can build on.
- A Go client library that can submit proposals but never approve or run them.
- A read-only terminal view of requests, projects, environments and the operation catalog.
- An installer that verifies signed releases, and a diagnostics command for local setups.

Security guarantees and their limits will be documented before the first release.

## Technology Focus

| Area | Technologies |
|---|---|
| Infrastructure as Code | Terraform, OpenTofu |
| Containers | Docker |
| Orchestration | Kubernetes |
| Configuration management | Ansible |
| AI assistants | Claude Code, GitHub Copilot CLI |

Platform support: macOS and Linux.

## Project Status

OpsForge is in active pre-release development. We are building it incrementally and validating architecture, security and reliability before each capability is offered. Editions and release details will be published before the first release.

## Links

- Website: https://opsforgedev.com
- GitHub: https://github.com/OpsForgeDev

---

*OpsForge — Engineering infrastructure. With AI. Under your control.*
