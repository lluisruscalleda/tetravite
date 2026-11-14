# Concepts and terminology

## Capability package vs AI model

An **AI model** is a computational model that infers or generates output. A **Tetravite** is a versioned operational wrapper for a capability, with a manifest, machine-readable input/output contracts and an execution convention. It can contain deterministic code, API integration, model calls, or combinations thereof. Therefore, a Tetravite is **not defined by whether it uses AI**.

## Four pillars

1. **Contract:** `tetravite.yaml`, schemas and versioned metadata state what a component accepts and returns.
2. **Execution:** entrypoint and runtime convention specify how to invoke it; actual resource control is the execution environment's responsibility.
3. **Trust:** schema validation, tests, error semantics and policy declarations support inspection, but do not guarantee safety or sandboxing.
4. **Composition:** structured outputs can be mapped to later workflow inputs without losing JSON types.

## Responsibility boundaries

- **Package:** implements one capability.
- **Spec:** defines the shared vocabulary and validation rules.
- **Runtime:** invokes a package under the host's execution environment.
- **Orchestrator:** orders and connects predefined workflow steps.
- **API:** offers a local HTTP surface for registering approved packages and requesting runs.

## What is not implemented

No autonomous LLM planning, general AI agent memory, hosted model inference, marketplace, remote package trust verification, or multi-tenant cloud control plane is implied by these concepts.
