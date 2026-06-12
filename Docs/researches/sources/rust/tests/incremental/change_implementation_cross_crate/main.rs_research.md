# Research: sources/rust/tests/incremental/change_implementation_cross_crate/main.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental recompilation coverage for source change scenario `main`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Test that we are able to reuse `main` despite the changes in the implementation of `foo` and | `bar`..

## Important APIs/Data Structures
functions: `main`.
Key attributes include `#![feature(rustc_attrs)]`, `#![crate_type = "bin"]`, `#![rustc_partition_reused(module = "main", cfg = "rpass2")]`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`rpass1`, `rpass2`). `cfg` gates select changed code paths, while `rustc_partition_reused` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `extern crate a`; auxiliary builds `aux-build: a.rs`; harness flags `compile-flags: -Zquery-dep-graph`; uses standard library collections/sync/runtime types.

## Integration Points
incremental test harness revisions and query dependency graph checks; codegen partition reuse/codegen assertions; cross-crate auxiliary build linkage.

## Risks
incremental cache behavior can change when compiler partitioning or dependency tracking changes.

## Test/Build Signals
Harness directives/signals: `revisions: rpass1 rpass2`, `aux-build: a.rs`, `compile-flags: -Zquery-dep-graph`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Zquery-dep-graph`; `revisions: rpass1 rpass2`; `aux-build: a.rs`; `ignore-backends: gcc`; partition reuse assertions.
