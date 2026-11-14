# TETRAVITE

**Four pillars. One intelligent component.**

**An open proposal for contract-driven, executable, verifiable and composable capabilities.**

> **Status: experimental proof of concept (v0.1.x).** TETRAVITE is not a ratified standard, a production SaaS, or a secure sandbox. The repositories below are separate reference projects. Their GitHub URLs must be configured before publishing this page.

## What is TETRAVITE?

A **Tetravite** is a portable, versioned **capability package** with a declared operational contract. It can execute ordinary Python code, call an external service, or integrate an AI model. The orchestrator composes these capabilities into workflows; the runtime invokes them; the API exposes a local HTTP interface; and the specification defines the common format.

**A Tetravite is not an AI model.** A model produces predictions or generated content. A Tetravite describes *how a capability is packaged and invoked*: input/output schemas, entrypoint, execution requirements, validation and composition. A Tetravite can use AI, but does not require AI. It is not necessarily an autonomous agent, a prompt, or a workflow engine.

## Why TETRA?

*Tetra-* comes from Greek for **four**. Every Tetravite is designed around four engineering pillars:

| Pillar | Question | Meaning |
| --- | --- | --- |
| **01 · Contract** | What does it do? | Versioned manifest, declared capability, JSON input/output schemas |
| **02 · Execution** | How does it run? | Entry point, runtime convention, timeouts and execution requirements |
| **03 · Trust** | How is it checked? | Validation, tests, permissions and explicit failures; isolation must be enforced externally |
| **04 · Composition** | How does it connect? | Typed outputs that other components and workflows can consume |

These are design principles, **not four AI models**. Trust declarations do not make arbitrary third-party code safe.

## The four core repositories

| Repository | Responsibility | Reference maturity |
| --- | --- | --- |
| **[tetravite-spec](https://github.com/YOUR_ORG/tetravite-spec)** | Defines the `tetravite.yaml` manifest, JSON schemas and validator | Proposal v0.1.0; `tetravite.dev/v1alpha1` |
| **[tetravite-runtime](https://github.com/YOUR_ORG/tetravite-runtime)** | Loads trusted packages, validates JSON and executes Python subprocesses | Local reference PoC v0.1.0 |
| **[tetravite-orchestrator](https://github.com/YOUR_ORG/tetravite-orchestrator)** | Resolves deterministic YAML workflows and composes component results | Local reference PoC v0.1.0 |
| **[tetravite-api](https://github.com/YOUR_ORG/tetravite-api)** | Exposes package registration, run submission and results through FastAPI | Local HTTP PoC v0.1.0 |

**Before publishing:** replace `YOUR_ORG` in the four links with your GitHub username or organization. The links are placeholders, not verified live repositories.

## Architecture

```mermaid
flowchart TD
    C[Client / SDK / dashboard] --> A[TETRAVITE API]
    A --> O[TETRAVITE Orchestrator]
    O --> R[TETRAVITE Runtime]
    R --> P[Tetravite capability package]
    S[TETRAVITE Spec: manifest and schemas] -.defines contracts for.-> P
    S -.referenced by.-> R
    P --> R
    R --> O
    O --> A
    A --> C
```

The orchestrator coordinates **predefined workflows**; it does not yet perform autonomous AI planning. The API is a local PoC, not an internet-facing hosted platform.

## How the pieces interact

1. A developer packages a capability with `tetravite.yaml` and JSON schemas according to **Spec**.
2. An operator approves a trusted package and makes it available to the local **Runtime**.
3. The **Orchestrator** resolves a declared workflow and invokes the runtime for each step.
4. The **Runtime** validates input, invokes the package, validates output and returns structured results.
5. The **API** lets a local client submit runs and inspect status/results.

See [Architecture](docs/architecture.md) and [Concepts](docs/concepts.md).

## Example Tetravite

**SEO Technical Auditor** is an illustrative package that audits one URL and emits a structured JSON report. It is **not** a fifth core infrastructure layer. Its repository is an optional example: **[seo-technical-auditor](https://github.com/YOUR_ORG/seo-technical-auditor)** (placeholder link).

## Getting started

- **Design a package:** start with [tetravite-spec](https://github.com/YOUR_ORG/tetravite-spec).
- **Run a trusted package locally:** follow [tetravite-runtime](https://github.com/YOUR_ORG/tetravite-runtime).
- **Compose multiple packages:** use [tetravite-orchestrator](https://github.com/YOUR_ORG/tetravite-orchestrator).
- **Expose local HTTP endpoints:** follow [tetravite-api](https://github.com/YOUR_ORG/tetravite-api).

Installation commands, tests, compatibility details and version-specific requirements live in each implementation repository, **not** in this documentation hub.

## What TETRAVITE is not

- Not a foundation model, model weights, or an LLM replacement.
- Not automatically an AI agent or autonomous planner.
- Not a prompt library or a ZIP format without an execution contract.
- Not a secure sandbox: the reference runtime executes trusted local Python code with host privileges.
- Not a production-ready multi-tenant SaaS or a distributed task platform.
- Not a formally adopted industry standard.

See [Security and limitations](docs/security.md) and [Roadmap](docs/roadmap.md).

## Documentation

- [Concepts and TETRA pillars](docs/concepts.md)
- [Architecture and responsibilities](docs/architecture.md)
- [Security, trust and limitations](docs/security.md)
- [Roadmap and project maturity](docs/roadmap.md)
- [Repository links and publishing checklist](docs/repositories.md)

## Project scope

This repository is the **documentation-only landing page** for the ecosystem. It intentionally contains **no runtime, API server, package code or executable tests**. Code and implementation-specific issues belong in the respective component repositories.

## License

Documentation in this repository is available under the [MIT License](LICENSE). This does not assert trademark rights over the name TETRAVITE.
