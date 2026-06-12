# Research: sources/rust/tests/incremental/cache-lint-expectation.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `cache-lint-expectation`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Regression test for #154878.

## Important APIs/Data Structures
functions: `main`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`bpass1`, `bpass2`). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
self-contained test fixture with no explicit imports beyond the Rust prelude/test harness.

## Integration Points
incremental test harness revisions and query dependency graph checks.

## Risks
incremental cache behavior can change when compiler partitioning or dependency tracking changes.

## Test/Build Signals
Harness directives/signals: `revisions: bpass1 bpass2`.
Expected validation signals include `revisions: bpass1 bpass2`.
