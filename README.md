# Open PAM Vault Adapter

**Language:** [Deutsch](README.de.md)

## What is Open PAM Vault Adapter?

The Open PAM Vault Adapter is intended to become an independently publishable
library for issuing, rotating, and revoking privileged secrets through HashiCorp
Vault. Open PAM approves privileged access (`AccessGrant`) and defines the
desired state, approvals, adoption, and verification; the adapter is intended to
implement the product-independent target contract for credential targets without
its own runtime, database, or secret store and without changes to the core. It
addresses Vault as a credential service for lease-based dynamic secrets through
approved mounts and roles; management of engines, roles, policies, and namespaces
is outside its scope.

## What can I do today?

Rules for this section: honest current state — what **now** works, not what
is planned. No success claim without executable evidence.

Current status: The requirements specification is available as a draft;
adapter code, completed technical and architecture views, and ADRs are not
yet available. The following harness commands are available:

- `make help` lists the available Make targets.
- `make baseline-verify` checks the vendored baseline `v7.2.0` offline for
  integrity and completeness.
- `make environment-check` checks the declared host tools against
  `tools/harness/environment-inventory.txt`.
- `make docs-check-host` checks documentation references once `d-check` has
  been provided via `make dcheck-fetch`.

## Why Open PAM Vault Adapter?

Vault issues dynamic secrets with leases, expiry, and revocation; already copied
secret values cannot be recalled. This adapter is intended to enforce exactly
the approved mounts, roles, lifetimes, and usage limits without storing or
logging secret values. Missing proof of enforcement results in refusal to issue,
and unverified revocation is reported as remaining exposure rather than full
revocation.

## Core principle

Open PAM remains authoritative for approval, desired state, and verification;
the adapter implements only the approved target specification. Secrets are
associated through their lease and a fixed reference to the `AccessGrant`; Open
PAM receives only references and non-secret metadata, never the secret value.

## What makes it trustworthy?

- **Process:** [`AGENTS.md`](AGENTS.md) (hard rules), [`harness/README.md`](harness/README.md) (source precedence, gates).
- **Contracts:** [`spec/lastenheft.md`](spec/lastenheft.md) (`LH-*` IDs with acceptance criteria); the technical and architectural views are in [`spec/specification.md`](spec/specification.md) and [`spec/architecture.md`](spec/architecture.md).
- **Gates:** `make baseline-verify` (baseline integrity), `make environment-check` (host tools), `make docs-check-host` (documentation references), and `make gates` (full run); `make help` shows the targets and their prerequisites.
- **Auditability:** Decisions in `docs/plan/adr/`, planning in `docs/plan/planning/`.
