# Research: sources/rust/tests/incremental/hashes/delayed_lints.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation hash stability coverage for `delayed_lints`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Some lints are emitted in `rustc_attr_parsing`, during ast lowering. | Emitting these lints is delayed until after ast lowering. | This test tests that the delayed hints are correctly hashed for incremental. | This attribute is here so the `has_delayed_lints` will be true on all revisions.

## Important APIs/Data Structures
traits: `Test`; functions: `main`.
Key attributes include `#![feature(rustc_attrs)]`, `#[rustc_clean(cfg="cpass2")]`, `#[rustc_clean(cfg="cpass3")]`.

## Control Flow
The harness compiles the crate across 3 revision(s) (`cpass1`, `cpass2`, `cpass3`). `cfg` gates select changed code paths, while `rustc_clean` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
harness flags `compile-flags: -Z query-dep-graph -O -Zincremental-ignore-spans`.

## Integration Points
incremental test harness revisions and query dependency graph checks; `#[rustc_clean]` / `#[rustc_dirty]` query-state assertions.

## Risks
query names and invalidation boundaries are compiler-internal and can shift.

## Test/Build Signals
Harness directives/signals: `revisions: cpass1 cpass2 cpass3`, `compile-flags: -Z query-dep-graph -O -Zincremental-ignore-spans`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Z query-dep-graph -O -Zincremental-ignore-spans`; `revisions: cpass1 cpass2 cpass3`; `ignore-backends: gcc`; `#[rustc_clean]` cache assertions.
