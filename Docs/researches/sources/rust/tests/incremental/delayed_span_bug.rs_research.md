# Research: sources/rust/tests/incremental/delayed_span_bug.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `delayed_span_bug`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
functions: `main`.
Key attributes include `#![feature(rustc_attrs)]`, `#[rustc_delayed_bug_from_inside_query]`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`bfail1`, `bfail2`). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
self-contained test fixture with no explicit imports beyond the Rust prelude/test harness.

## Integration Points
incremental test harness revisions and query dependency graph checks.

## Risks
incremental cache behavior can change when compiler partitioning or dependency tracking changes.

## Test/Build Signals
Harness directives/signals: `revisions: bfail1 bfail2`, `failure-status: 101`.
Expected validation signals include `revisions: bfail1 bfail2`.
