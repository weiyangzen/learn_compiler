# Research: sources/rust/tests/incremental/callee_caller_cross_crate/b.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `b`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
functions: `call_function0`, `call_function1`, `main`.
Key attributes include `#![feature(rustc_attrs)]`, `#[rustc_clean(except="typeck_root", cfg="rpass2")]`, `#[rustc_clean(cfg="rpass2")]`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`rpass1`, `rpass2`). `cfg` gates select changed code paths, while `rustc_clean` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `extern crate a`; auxiliary builds `aux-build:a.rs`; harness flags `compile-flags:-Z query-dep-graph`.

## Integration Points
incremental test harness revisions and query dependency graph checks; `#[rustc_clean]` / `#[rustc_dirty]` query-state assertions; cross-crate auxiliary build linkage.

## Risks
query names and invalidation boundaries are compiler-internal and can shift.

## Test/Build Signals
Harness directives/signals: `aux-build:a.rs`, `revisions:rpass1 rpass2`, `compile-flags:-Z query-dep-graph`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags:-Z query-dep-graph`; `revisions:rpass1 rpass2`; `aux-build:a.rs`; `ignore-backends: gcc`; `#[rustc_clean]` cache assertions.
