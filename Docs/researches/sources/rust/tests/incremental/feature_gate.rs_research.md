# Research: sources/rust/tests/incremental/feature_gate.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `feature_gate`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: This test makes sure that we detect changed feature gates. | [bfail2]~^ ERROR: "unadjusted" ABI is an implementation detail and perma-unstable.

## Important APIs/Data Structures
functions: `main`.
Key attributes include `#![feature(rustc_attrs)]`, `#![cfg_attr(rpass1, feature(abi_unadjusted))]`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`rpass1`, `bfail2`). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
harness flags `compile-flags: -Z query-dep-graph`.

## Integration Points
incremental test harness revisions and query dependency graph checks.

## Risks
incremental cache behavior can change when compiler partitioning or dependency tracking changes.

## Test/Build Signals
Harness directives/signals: `revisions: rpass1 bfail2`, `compile-flags: -Z query-dep-graph`.
Expected validation signals include `compile-flags: -Z query-dep-graph`; `revisions: rpass1 bfail2`.
