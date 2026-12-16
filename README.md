# theapotheosisgroup/.github

The organization-wide repository of The Apotheosis Group. It holds:

- the public organization profile ([`profile/README.md`](profile/README.md));
- the engineering standards every TAG repository follows ([`standards/`](standards/README.md));
- the shared, reusable GitHub Actions workflows ([`.github/workflows/`](.github/workflows/)) and the workflow templates that call them ([`workflow-templates/`](workflow-templates/));
- the default community health files: [contributing guide](CONTRIBUTING.md), [security policy](SECURITY.md), [code of conduct](CODE_OF_CONDUCT.md), [issue templates](.github/ISSUE_TEMPLATE/) and the [pull request template](.github/pull_request_template.md).

**This repository is public.** It holds policy and interfaces only. Architecture, deployment, identity and security details of the platform live in private repositories (see [Where the other documents live](#where-the-other-documents-live)).

## How the organization is structured

TAG is an agent-first, organization-to-organization back-office platform. Its code is split into repositories with one owner per domain. Each repository publishes its contracts, and the others depend on those contracts rather than on its internals. The standards that govern these boundaries are in [`standards/ARCHITECTURE.md`](standards/ARCHITECTURE.md).

```mermaid
flowchart LR
  harness[tag-harness<br/>experience]
  backoffice[tag-backoffice<br/>business execution]
  agents[tag-agents<br/>agent execution]
  connectors[tag-connectors<br/>external integrations]
  knowledge[tag-knowledge<br/>the organization's knowledge]
  skills[tag-skills<br/>portable skills]
  mcp[tag-mcp<br/>client-facing MCP]
  gateway[tag-agent-gateway<br/>agent gateway]
  platform[tag-platform<br/>infrastructure]
  aletia[aletia<br/>standalone trust product]

  harness --> backoffice
  harness --> mcp
  harness --> gateway
  harness -. published APIs .-> aletia
  backoffice --> connectors
  backoffice --> agents
  backoffice --> knowledge
  backoffice --> gateway
  backoffice -. published APIs .-> aletia
  agents --> connectors
  agents --> knowledge
  agents --> gateway
  gateway --> connectors
  gateway -. published APIs .-> aletia
  mcp --> backoffice
  mcp --> knowledge
  skills -. refer to .-> mcp
  platform -. deploys .-> harness & backoffice & agents & connectors & knowledge & mcp & gateway
```

Arrows are logical dependencies on published contracts, not network permissions. aletia is a separate product; TAG uses it only through its published APIs.

## Repository catalogue

This table is the canonical list. Visibility is **Public** or **Private**. Repository status uses the repository lifecycle labels defined in [`standards/DOCUMENTATION.md`](standards/DOCUMENTATION.md#repository-status-labels); repositories are not components, so the component status labels do not apply to them.

### Organization

| Repository | Visibility | Responsibility | Repository status |
| --- | --- | --- | --- |
| `.github` | **Public** | Organization profile, engineering standards, reusable workflows, templates and community defaults | Active |
| `.github-private` | Private | Member-only organization profile | Active |

### TAG platform

One owner per domain, in the same words as the [ownership table](standards/ARCHITECTURE.md#ownership). A **New** repository may already hold some implemented components; its own README gives the status of each. `tag-knowledge` holds none yet.

| Repository | Visibility | Responsibility | Repository status |
| --- | --- | --- | --- |
| `tag-harness` | Private | Personal workspace experience: conversations, work, documents, organization context | Active |
| `tag-backoffice` | Private | Finance, People and Governance business execution | Active |
| `tag-agents` | Private | Agent definitions, capability metadata, generic agent execution, agent identity | New |
| `tag-knowledge` | Private | The organization's knowledge, its open format (Open Knowledge Format, OKF) and the MCP server agents read it from and contribute to | New |
| `tag-connectors` | Private | External provider communication, OAuth connection lifecycle, provider credential custody | New |
| `tag-skills` | **Public** | Portable skills in the open Agent Skills format | Active |
| `tag-mcp` | Private | Client-facing MCP servers: discovery, authorization metadata, routing and tool exposure | New |
| `tag-agent-gateway` | Private | The agent gateway: one front door for model calls, MCP tool calls and agent-to-agent (A2A) calls | New |
| `tag-platform` | Private | Shared infrastructure and deployment topology | Active |

### Brand and website

| Repository | Visibility | Responsibility | Repository status |
| --- | --- | --- | --- |
| `tag-brand` | Private | Brand mark, design tokens and guidelines | Active |
| `tag-website` | Private | Marketing website | Active |

### Standalone products

Separate from TAG. TAG consumes them only through their published APIs.

| Repository | Visibility | Responsibility | Repository status |
| --- | --- | --- | --- |
| `aletia` | Private | Trust and business records: parties, Nexuses, permissions, append-only ledger | Active |

### Forks of open-source projects

| Repository | Visibility | Responsibility | Repository status |
| --- | --- | --- | --- |
| `xero-mcp-server` | Private | MCP server for Xero, forked from `XeroAPI/xero-mcp-server`; source for `tag-connectors` and `tag-mcp` | Active |
| `daytona` | **Public** | Unmodified fork of `daytonaio/daytona`, sandboxes for running AI-generated code | Not in scope |

Private forks that are not in use are not listed.

### Legacy repositories

Migration sources. They are preserved: not renamed, archived or deleted.

| Repository | Visibility | Responsibility | Repository status |
| --- | --- | --- | --- |
| `tag-mvp-ux` | Private | Original platform application; source for `aletia`, `tag-agents` and part of `tag-connectors` | Legacy source |
| `TAG-Gateway` | Private | Original vendor gateway; primary source for `tag-connectors` | Legacy source |
| `truss-interfaces` | Private | Original client and firm portals; source for `tag-harness` | Legacy source |
| `truss-mobile` | Private | Original TRUSS mobile app | Legacy source |
| `cardano-api`, `escrow-plutus`, `marlowe-test`, `equipment-payment` | Private | 2022 experiments, not part of TAG | Not in scope |

**Which repositories may be public.** Repositories are private by default. SDKs and other repositories meant for end users or external developers may be made public, each by its own ADR ([`standards/REPOSITORIES.md`](standards/REPOSITORIES.md#visibility)).

## Engineering standards

The [standards index](standards/README.md) maps each of the 20 required conventions to the file that defines it.

| Standard | Covers |
| --- | --- |
| [ARCHITECTURE](standards/ARCHITECTURE.md) | Principles, ownership, dependency rules, module boundaries |
| [REPOSITORIES](standards/REPOSITORIES.md) | Naming, required files, visibility, branches and pull requests |
| [CODE-STYLE](standards/CODE-STYLE.md) | Style per language, package managers, dependency locking and upgrades |
| [API-CONTRACTS](standards/API-CONTRACTS.md) | Contract ownership, OpenAPI and JSON Schema, compatibility |
| [AGENTS-AND-SKILLS](standards/AGENTS-AND-SKILLS.md) | Agent definitions, registry, plugin format, skills, coding agents |
| [MCP-STANDARDS](standards/MCP-STANDARDS.md) | MCP ownership, authorization and testing |
| [IDENTITY-AND-AUTH](standards/IDENTITY-AND-AUTH.md) | Authentication, delegated authorization, DIDs |
| [TESTING](standards/TESTING.md) | Test levels and minimum security coverage |
| [CI-CD](standards/CI-CD.md) | Blocking CI, shared workflows, pinning, releases, administrator steps |
| [TERRAFORM](standards/TERRAFORM.md) | Infrastructure code, modules and state ownership |
| [SECURITY](standards/SECURITY.md) | Secrets, supply chain, vulnerabilities and incident response |
| [OBSERVABILITY](standards/OBSERVABILITY.md) | Logging, tracing and correlation IDs |
| [DOCUMENTATION](standards/DOCUMENTATION.md) | Required documents, ADRs and status labels |
| [RELEASES](standards/RELEASES.md) | Versioning, deprecation, release and rollback |

Decisions behind the standards are recorded as ADRs in [`docs/adr/`](docs/adr/).

## Shared workflows

Other repositories call these with `uses: theapotheosisgroup/.github/.github/workflows/<file>@<sha>`. Inputs, pinning rules and required permissions are in [`standards/CI-CD.md`](standards/CI-CD.md#shared-workflows).

| Workflow | Purpose |
| --- | --- |
| [`reusable-node-ci.yml`](.github/workflows/reusable-node-ci.yml) | Node.js and TypeScript: lockfile install with the repository's own npm or pnpm, format, lint, typecheck, unit and contract tests, build |
| [`reusable-python-ci.yml`](.github/workflows/reusable-python-ci.yml) | Python with uv: `uv sync --frozen`, Ruff, Pyright, import boundaries, pytest, contract tests |
| [`reusable-container-ci.yml`](.github/workflows/reusable-container-ci.yml) | hadolint, image build without push, Trivy scan, SBOM artifact |
| [`reusable-terraform-ci.yml`](.github/workflows/reusable-terraform-ci.yml) | Terraform or OpenTofu: fmt, validate, TFLint, Trivy policy scan; no credentials |
| [`reusable-security.yml`](.github/workflows/reusable-security.yml) | gitleaks secret scanning, OSV-Scanner vulnerabilities and license policy, optional dependency review |

This repository proves each one runs: [`self-test.yml`](.github/workflows/self-test.yml) calls every reusable workflow against the small fixtures in [`tests/fixtures/`](tests/fixtures/README.md) on every pull request.

## Where the other documents live

The reorganization defines a set of ecosystem documents. Those that describe internal architecture, identity, security or deployment are **not** in this public repository:

| Document | Where it lives |
| --- | --- |
| `DEPLOYMENT_TOPOLOGY.md`, `TERRAFORM_STATE_OWNERSHIP.md` | Private: `tag-platform`, under `docs/architecture/` |
| `TAG_ECOSYSTEM_ARCHITECTURE.md`, `SERVICE_DEPENDENCY_GRAPH.md`, `API_AND_MCP_CATALOG.md`, `AGENT_AND_SKILL_CATALOG.md`, `IDENTITY_AND_DELEGATION.md`, `SECURITY_INVARIANTS.md`, `LEGACY_MIGRATION_MATRIX.md`, `D03_READINESS.md` | Private. A follow-up task places them in a private repository and links them from the member-only profile. |
| `REPOSITORY_OWNERSHIP_MATRIX.md` | Public part: the [catalogue above](#repository-catalogue). Component-level ownership: private, with the documents above. |
| `CI_CD_STANDARDS.md` | Here: [`standards/CI-CD.md`](standards/CI-CD.md) |
| `RELEASE_AND_ROLLBACK.md` | Policy here: [`standards/RELEASES.md`](standards/RELEASES.md). Per-service runbooks: private, beside each service. |

## Contributing to this repository

Read [CONTRIBUTING.md](CONTRIBUTING.md). Changes to a reusable workflow must keep [`self-test.yml`](.github/workflows/self-test.yml) green, and a breaking change to a workflow's inputs needs a new major release ([`standards/RELEASES.md`](standards/RELEASES.md#releasing-this-repository)).
