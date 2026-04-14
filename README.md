# LeSearch Protocol

Wire protocol specification for [LeSearch](https://github.com/aryateja2106/lesearch), the self-hosted agent control plane.

This repo is the canonical home of the specification. The Rust reference types live in the main `lesearch` workspace at `crates/lesearch-protocol`.

- **Current version:** v0.1.0 (draft, additive revisions only until v1.0)
- **Spec:** [`SPEC.md`](SPEC.md)
- **License:** Apache-2.0

## Conformance

Any client — CLI, desktop, web, mobile, third-party A2A — that implements [`SPEC.md`](SPEC.md) can speak to a `lesearch-daemon`. The daemon implementation is authoritative for runtime behavior; this spec is authoritative for wire compatibility.

## Versioning Commitments

- MINOR bumps are additive-only (new methods, new optional fields, new events)
- MAJOR bumps expose a versioned WebSocket path (`/ws/v2`); the previous MAJOR is supported for ≥ 6 months
- Unknown JSON fields MUST be ignored by clients

## Why a Separate Repo

Keeping the spec independent from any implementation:

1. External authors (third-party A2A clients, alternative daemons) have a stable URL to cite
2. Spec revisions go through their own PR flow
3. Clients that only consume the wire format don't need to vendor the whole daemon tree

Other artifacts — code generation templates, conformance tests, example transcripts — land here over time. None are required for conformance.
