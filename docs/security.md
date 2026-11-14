# Security and limitations

**Do not expose the current reference API or runtime to the public internet.** They are experimental local tools intended for trusted packages only.

- A syntactically valid manifest is **not** a security assessment of the underlying code.
- The runtime's Python subprocess inherits host-level access unless an external sandbox is supplied.
- The current implementation does not enforce filesystem isolation, egress restrictions or CPU/memory quotas.
- The API's SQLite and in-process thread execution are not a durable distributed job queue.
- The API does not implement tenant separation, complete secret management, rate limiting or production authentication lifecycle.
- A user-uploaded or unknown ZIP must not be executed simply because schema validation succeeds.

## Before production

Use isolated workers/containers or VMs, least-privilege credentials, package integrity/signatures, constrained network and filesystem access, resource limits, audit logging, durable queues, secret management, multi-tenant authorization and independent security review.

Detailed implementation limitations belong to each component repository.
