# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-api/Cargo.toml

## Purpose
Cargo manifest for the RPC API crate used to communicate with rust-analyzer's proc-macro server.

## Important APIs/Data Structures
Declares dependencies on serde, serde_json, tracing, rustc-hash, indexmap, paths with serde, tt, stdx, span, intern, postcard, semver, rayon, and optional `proc-macro-srv`.

## Control Flow
Feature flags include `sysroot-abi`, `default = []`, and `in-rust-tree`; library doctests are disabled.

## Dependencies
Combines workspace crates with serialization/transport dependencies; `sysroot-abi` gates direct server ABI support through `proc-macro-srv`.

## Integration Points
Builds the client-side protocol layer used by rust-analyzer to discover and expand proc macros through a helper process.

## Risks
Feature dependency wiring must match workspace and in-tree builds. Serialization dependency changes can break wire compatibility with proc-macro-srv.

## Test/Build Signals
Validated by cargo check/test for proc-macro-api users and by integration tests that launch proc-macro server processes.
