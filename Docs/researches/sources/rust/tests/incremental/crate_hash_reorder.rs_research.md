# Research: sources/rust/tests/incremental/crate_hash_reorder.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `crate_hash_reorder`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Test that the crate hash is not affected by reordering items. | Check that reordering otherwise identical items is not considered a | change at all. | But removing an item, naturally, is..

## Important APIs/Data Structures
structs: `X`, `Y`, `X`; functions: `main`.
Key attributes include `#![feature(rustc_attrs)]`, `#[rustc_clean(cfg = "rpass2")]`, `#[rustc_clean(except="hir_crate", cfg = "rpass3")]`.

## Control Flow
The harness compiles the crate across 3 revision(s) (`rpass1`, `rpass2`, `rpass3`). `cfg` gates select changed code paths, while `rustc_clean` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
harness flags `compile-flags: -Z query-dep-graph`.

## Integration Points
incremental test harness revisions and query dependency graph checks; `#[rustc_clean]` / `#[rustc_dirty]` query-state assertions.

## Risks
query names and invalidation boundaries are compiler-internal and can shift; revision-gated code must remain synchronized across passes.

## Test/Build Signals
Harness directives/signals: `revisions:rpass1 rpass2 rpass3`, `compile-flags: -Z query-dep-graph`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Z query-dep-graph`; `revisions:rpass1 rpass2 rpass3`; `ignore-backends: gcc`; `#[rustc_clean]` cache assertions.
