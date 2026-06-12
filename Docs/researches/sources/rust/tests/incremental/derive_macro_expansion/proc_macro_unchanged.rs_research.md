# Research: sources/rust/tests/incremental/derive_macro_expansion/proc_macro_unchanged.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `proc_macro_unchanged`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: This test tests that derive proc macro execution is cached..

## Important APIs/Data Structures
structs: `Foo`; functions: `main`.
Key attributes include `#![feature(rustc_attrs)]`, `#[rustc_clean(cfg = "rpass2", loaded_from_disk = "derive_macro_expansion")]`, `#[derive(Nothing)]`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`rpass1`, `rpass2`). `cfg` gates select changed code paths, while `rustc_clean` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `extern crate derive_nothing`; harness flags `compile-flags: -Zquery-dep-graph -Zcache-proc-macros`.

## Integration Points
incremental test harness revisions and query dependency graph checks; `#[rustc_clean]` / `#[rustc_dirty]` query-state assertions.

## Risks
query names and invalidation boundaries are compiler-internal and can shift; revision-gated code must remain synchronized across passes.

## Test/Build Signals
Harness directives/signals: `proc-macro:derive_nothing.rs`, `revisions:rpass1 rpass2`, `compile-flags: -Zquery-dep-graph -Zcache-proc-macros`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Zquery-dep-graph -Zcache-proc-macros`; `revisions:rpass1 rpass2`; `ignore-backends: gcc`; `#[rustc_clean]` cache assertions.
