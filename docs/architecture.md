# Architecture

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Orchestrator
    participant Runtime
    participant Package
    Client->>API: POST run / workflow
    API->>Orchestrator: Execute defined workflow (if requested)
    Orchestrator->>Runtime: Invoke approved package + JSON input
    Runtime->>Runtime: Validate input schema
    Runtime->>Package: Execute Python entrypoint
    Package-->>Runtime: JSON output
    Runtime->>Runtime: Validate output schema
    Runtime-->>Orchestrator: Result / error
    Orchestrator-->>API: Workflow result
    API-->>Client: Status and result
```

A direct single-package run may use the runtime without a multi-step orchestration graph.

## Ownership of responsibilities

| Concern | Owner |
| --- | --- |
| Manifest semantics | `tetravite-spec` |
| Local package invocation and JSON schema checks | `tetravite-runtime` |
| Workflow graph and reference substitution | `tetravite-orchestrator` |
| HTTP, local authentication, SQLite metadata | `tetravite-api` |
| Actual business functionality | Individual Tetravite package |

## Versioning

The current reference family is v0.1.0, with an experimental `tetravite.dev/v1alpha1` manifest identifier. Alpha compatibility can change. `tetravite.dev` is a proposed namespace and does not assert domain ownership.

## Non-goals

This repository does not distribute or start the other services. It is a navigation and architectural documentation hub.
