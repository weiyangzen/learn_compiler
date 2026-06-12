# Research: sources/rust/tests/incremental/hash-module-order.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `hash-module-order`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Tests that module hashing depends on the order of the items | (since the order is exposed through `Mod.item_ids`). | Changing the order of items (while keeping `Span`s the same) | should still result in `hir_owner` being invalidated..

## Important APIs/Data Structures
modules: `foo`, `foo`; structs: `First`, `Second`, `Second`, `First`; functions: `main`.
Key attributes include `#![feature(rustc_attrs)]`, `#[rustc_clean(cfg="rpass1",except="opt_hir_owner_nodes")]`, `#[rustc_clean(cfg="rpass2",except="opt_hir_owner_nodes")]`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`rpass1`, `rpass2`). `cfg` gates select changed code paths, while `rustc_clean` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
harness flags `compile-flags: -Z incremental-ignore-spans -Z query-dep-graph`.

## Integration Points
incremental test harness revisions and query dependency graph checks; `#[rustc_clean]` / `#[rustc_dirty]` query-state assertions.

## Risks
query names and invalidation boundaries are compiler-internal and can shift; revision-gated code must remain synchronized across passes.

## Test/Build Signals
Harness directives/signals: `revisions: rpass1 rpass2`, `compile-flags: -Z incremental-ignore-spans -Z query-dep-graph`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Z incremental-ignore-spans -Z query-dep-graph`; `revisions: rpass1 rpass2`; `ignore-backends: gcc`; `#[rustc_clean]` cache assertions.
