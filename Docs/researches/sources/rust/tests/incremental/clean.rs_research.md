# Research: sources/rust/tests/incremental/clean.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `clean`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Sanity check for the dirty-clean system. Give the opposite | annotations that we expect to see, so that we check that errors are | reported. | [bfail2]~^ ERROR `opt_hir_owner_nodes(y)` should be dirty but is not.

## Important APIs/Data Structures
functions: `main`, `x`, `x`, `y`, `z`; modules: `x`, `y`, `z`.
Key attributes include `#![allow(warnings)]`, `#![feature(rustc_attrs)]`, `#[rustc_clean(`, `#[rustc_clean(except="typeck_root", cfg="bfail2")]`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`rpass1`, `bfail2`). `cfg` gates select changed code paths, while `rustc_clean` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `use x`; harness flags `compile-flags: -Z query-dep-graph`.

## Integration Points
incremental test harness revisions and query dependency graph checks; `#[rustc_clean]` / `#[rustc_dirty]` query-state assertions.

## Risks
query names and invalidation boundaries are compiler-internal and can shift; revision-gated code must remain synchronized across passes.

## Test/Build Signals
Harness directives/signals: `revisions: rpass1 bfail2`, `compile-flags: -Z query-dep-graph`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Z query-dep-graph`; `revisions: rpass1 bfail2`; `ignore-backends: gcc`; `#[rustc_clean]` cache assertions.
