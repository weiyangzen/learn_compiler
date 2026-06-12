# Research: sources/rust/tests/incremental/cyclic-trait-hierarchy.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `cyclic-trait-hierarchy`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Adapted from rust-lang/rust#58813 | [bfail2]~^ ERROR cycle detected when computing the super predicates of `T2`.

## Important APIs/Data Structures
traits: `T2`, `T2`, `T1`; functions: `main`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`rpass1`, `bfail2`). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
self-contained test fixture with no explicit imports beyond the Rust prelude/test harness.

## Integration Points
incremental test harness revisions and query dependency graph checks.

## Risks
revision-gated code must remain synchronized across passes.

## Test/Build Signals
Harness directives/signals: `revisions: rpass1 bfail2`.
Expected validation signals include `revisions: rpass1 bfail2`.
