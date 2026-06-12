# Research: sources/rust/src/bootstrap/src/utils/tests/mod.rs

## Purpose

This test support module provides common bootstrap test context construction for utils tests. It creates temporary source/output roots, initializes a minimal `Config`/`Build`/`Builder`, and exposes helper builders so tests can exercise utility code without a full bootstrap checkout.

## Important APIs and Data Structures

Key structures are `TestCtx` and `ConfigBuilder`. `TestCtx::new`, `TestCtx::builder`, and `TestCtx::config` provide initialized test state. `ConfigBuilder` methods set up paths, host/target, dry-run behavior, and bootstrap flags before producing a `Config`.

## Control Flow

Tests call into the builder helpers to get a temporary filesystem and a deterministic bootstrap configuration. The module wires submodules such as `git` and `shared_helpers_tests`, then utilities under test can use the lightweight `Builder` to resolve host targets and config paths.

## Dependencies

It depends on `tempfile::TempDir`, bootstrap `Config`, `Flags`, `Build`, `Builder`, `DryRun`, `get_host_target`, `PathBuf`, and test submodules. The helpers also rely on thread-local or per-test temporary roots for isolation.

## Integration Points

The module is the integration surface between utility unit tests and bootstrap core types. It allows tests under `bootstrap/src/utils/tests` to share a realistic but minimal configuration rather than manually assembling `Build` internals each time.

## Risks

Because these helpers construct core bootstrap state, stale defaults can make tests pass under conditions that differ from real bootstrap. Temporary directory lifetimes must outlive any path use, and host/target defaults need to track bootstrap config changes.

## Test and Build Signals

Signals are `cargo test -p bootstrap utils::tests`, successful compilation of test-only helpers, isolated temporary directories per test, and failures when bootstrap `Config` or `Builder` construction contracts change.
