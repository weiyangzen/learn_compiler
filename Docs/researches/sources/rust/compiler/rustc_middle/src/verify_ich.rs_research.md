# Research: sources/rust/compiler/rustc_middle/src/verify_ich.rs

## Purpose
This file verifies incremental compilation hashes for green query results. It recomputes a query result fingerprint and compares it with the fingerprint loaded from the previous dependency graph.

## Important APIs/data structures
`incremental_verify_ich` is the public entry point. It receives `TyCtxt`, previous dependency graph data, the query result, the previous serialized dep-node index, an optional hash function, and a formatting callback. Helper functions handle non-green nodes and mismatches. A thread-local `INSIDE_VERIFY_PANIC` prevents recursive mismatch reporting from double-panicking.

## Control flow
The verifier first checks that the previous index is green. If not, it panics through `incremental_verify_ich_not_green`. It then computes the new fingerprint using `tcx.with_stable_hashing_context` when a hash callback is supplied, or `Fingerprint::ZERO` otherwise. If the new and previous fingerprints differ, `incremental_verify_ich_failed` emits an incremental-compilation diagnostic and panics with a formatted result.

The failure path detects reentrant verification panics. The first failure emits a diagnostic suggesting `cargo clean -p <crate>` or generic cache cleanup, then panics. Reentrant failures emit a shorter `Reentrant` diagnostic and restore the guard.

## Dependencies
The file depends on dependency graph data/indexes, stable hashing state, fingerprints, local crate naming, Cargo invocation detection, diagnostics from `crate::error`, and tracing instrumentation.

## Integration points
Incremental query execution calls this verifier when validating cached green results. It connects query result stable hashing, dep-graph persistence, and user-facing diagnostics for unstable fingerprints.

## Risks
Formatting the query result during panic can trigger more queries, so the reentrancy guard is essential. Hash callbacks must be stable and avoid span-sensitive data unless deliberately excluded by the hashing context. False positives cause hard panics and cache-cleaning diagnostics.

## Test/build signals
Relevant tests are incremental compilation suites, stable-hash regression tests, green-node cache loading checks, and scenarios that intentionally produce or guard against unstable fingerprints.
