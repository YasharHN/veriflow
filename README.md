# VeriFlow

An open-source, self-hosted workflow orchestration and automation platform built with enterprise security, governance, and native AI/MCP integration from day one.

## Why VeriFlow Exists

After 18+ years designing enterprise architectures and large-scale data platforms, one gap keeps showing up across teams: there is no good open-source middle ground for enterprise automation.

* **Lightweight automation tools** (like n8n) are easy to wire up, but they lack strict multi-tenancy, fine-grained RBAC, immutable audit trails, and compliance guardrails required in regulated environments.
* **Heavy orchestration engines** (like Airflow or Temporal) are reliable at scale, but they require too much engineering overhead just to connect everyday business workflows, event triggers, and AI agent tools.

VeriFlow bridges that gap—giving platform engineers, architects, and DevOps teams a self-hosted foundation that handles both deterministic event-driven workflows and AI/MCP orchestration without vendor lock-in.

## Core Design Principles

* **Governance & Security First:** Built-in role-based access control (RBAC), secrets isolation, policy enforcement, and immutable audit logging rather than bolting them on later.
* **Deterministic + AI/MCP Workflows:** Native support for standard API/event triggers alongside Model Context Protocol (MCP) tool execution with human-in-the-loop approval gates.
* **Resilient Execution:** Durable state tracking, idempotent step execution, configurable retry policies, and dead-letter queues.
* **Self-Hosted & Cloud-Native:** Designed to run cleanly via Docker and Kubernetes with zero mandatory external SaaS dependencies.

## Planned Architecture

```text
├── engine/          # Core workflow state machine, scheduler, and retry workers
├── governance/      # RBAC, policy engine, secrets management, and audit logs
├── connectors/      # Event triggers, REST/webhook adapters, and MCP server bridge
├── api/             # Control plane REST/gRPC APIs
└── deploy/          # Docker Compose and Kubernetes manifests
