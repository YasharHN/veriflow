# VeriFlow

VeriFlow is an open-source, self-hosted enterprise workflow and automation platform for building secure, auditable, and AI-enabled automation across an organization.

It combines deterministic workflows with Model Context Protocol (MCP) integrations, while providing role-based access control (RBAC), audit trails, and governance suitable for regulated enterprise environments.

## Why VeriFlow

Enterprise automation typically forces teams to choose between lightweight tools that lack strict governance and heavyweight orchestration platforms that add significant operational complexity.

VeriFlow bridges that gap with:

- **Enterprise RBAC:** Fine-grained roles and permissions for organizations, workspaces, workflows, and actions.
- **Immutable audit trails:** Tamper-resistant records of configuration changes, executions, approvals, and access events.
- **AI and MCP support:** Connect AI assistants and agents to approved tools through the Model Context Protocol.
- **Human approval gates:** Require explicit authorization for sensitive or high-impact workflow steps.
- **Self-hosted deployment:** Retain control over infrastructure, data, and access with no required external SaaS dependency.
- **Resilient execution:** Durable state, idempotent steps, retries, scheduling, and dead-letter handling.

## Core Capabilities

- Workflow orchestration and event-driven automation
- REST and webhook integrations
- MCP server and tool integration
- Multi-tenant organizations and workspaces
- Role-based access control and policy enforcement
- Secrets isolation and scoped credentials
- Execution history and immutable audit logging
- Configurable approval workflows
- Docker and Kubernetes deployment
- API-first integrations through REST and gRPC

## How It Works

VeriFlow separates workflow definitions from execution infrastructure. A workflow is triggered by an event, API call, schedule, or AI/MCP request, then moves through governed steps that are recorded and can pause for approval.

```text
Triggers -> Workflow Engine -> Policy and RBAC Checks -> Actions/MCP Tools
                                      |
                                      v
                            Durable State + Audit Trail
```

## Planned Architecture

```text
├── engine/          # Workflow state machine, scheduler, and retry workers
├── governance/      # RBAC, policy engine, secrets, and audit logs
├── connectors/      # Event triggers, REST/webhooks, and MCP bridge
├── api/             # Control plane REST/gRPC APIs
├── ui/              # Workflow, administration, and audit interfaces
└── deploy/          # Docker Compose and Kubernetes manifests
```

## v0.1 to v1.0 Roadmap

### v0.1 — Foundation

- Repository and project scaffolding
- Core workflow and step model
- Local development environment
- Basic REST API
- Initial audit event schema
- Docker Compose deployment

### v0.2 — Governed Execution

- Durable workflow state and resumable execution
- Retry policies and dead-letter handling
- Workflow secrets and scoped credentials
- RBAC foundations
- Execution and audit history

### v0.3 — Enterprise Identity

- Organization and workspace management
- Fine-grained roles and permissions
- OIDC and enterprise identity provider integration
- Team-based access policies
- API authentication and service accounts

### v0.4 — Extensible Integrations

- REST and webhook connectors
- Event sources and schedules
- MCP client and server integration
- Tool allowlists and scoped permissions
- Pluggable connector SDK

### v0.5 — AI-Assisted Automation

- AI/MCP workflow actions
- Human-in-the-loop approval gates
- Prompt and tool-call audit capture
- Risk and policy evaluation hooks
- AI execution controls and budgets

### v0.6 — Operations and Reliability

- Kubernetes deployment
- Metrics, tracing, and health checks
- Horizontal worker scaling
- Workflow versioning and rollback
- Backup and restore guidance

### v0.7 — Developer Experience

- Workflow editor and management UI
- CLI for validation and deployment
- SDKs and example workflows
- Configuration as code
- Comprehensive API documentation

### v0.8 — Enterprise Governance

- Policy-as-code enforcement
- Immutable audit trail export
- Retention and compliance controls
- Multi-region execution options
- Security hardening and threat modeling

### v0.9 — Release Candidate

- Public beta and migration guides
- Upgrade and compatibility guarantees
- Performance and scale testing
- High availability and disaster recovery validation
- Security review and dependency audits

### v1.0 — General Availability

- Stable workflow and API contracts
- Production-grade RBAC and audit trails
- Supported AI/MCP integrations
- Production Docker and Kubernetes deployments
- Enterprise security and observability baselines
- Long-term maintenance and release process

## Contributing

Contributions are welcome. Before submitting a pull request:

1. Create a focused issue describing the problem or proposal.
2. Follow the project's coding and testing conventions.
3. Add or update tests for behavior changes.
4. Include documentation for user-visible features.

## License

VeriFlow is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
