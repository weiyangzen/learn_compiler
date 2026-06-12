# Research: sources/rust/tests/incremental/hashes/closure_expressions.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation hash stability coverage for `closure_expressions`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: This test case tests the incremental compilation hash (ICH) implementation | for closure expression. | The general pattern followed here is: Change one thing between rev1 and rev2 | and make sure that the hash has changed, then change nothing between rev2 and.

## Important APIs/Data Structures
functions: `change_closure_body`, `change_closure_body`, `add_parameter`, `add_parameter`, `change_parameter_pattern`, `change_parameter_pattern`, `add_move`, `add_move`, `add_type_ascription_to_parameter`, `add_type_ascription_to_parameter`, `change_parameter_type`, `change_parameter_type`.
Key attributes include `#![allow(warnings)]`, `#![feature(rustc_attrs)]`, `#![crate_type="rlib"]`, `#[rustc_clean(cfg="bpass2", except="opt_hir_owner_nodes")]`, `#[rustc_clean(cfg="bpass3")]`, `#[rustc_clean(cfg="bpass5", except="opt_hir_owner_nodes")]`, `#[rustc_clean(cfg="bpass6")]`, `#[rustc_clean(cfg="bpass2", except="opt_hir_owner_nodes, typeck_root")]`, `#[rustc_clean(cfg="bpass5", except="opt_hir_owner_nodes, typeck_root")]`, `#[rustc_clean(cfg = "bpass2", except = "opt_hir_owner_nodes, typeck_root")]`, `#[rustc_clean(cfg = "bpass3")]`, `#[rustc_clean(cfg = "bpass5", except = "opt_hir_owner_nodes, typeck_root")]`, and 3 more.

## Control Flow
The harness compiles the crate across 6 revision(s) (`bpass1`, `bpass2`, `bpass3`, `bpass4`, `bpass5`, `bpass6`). `cfg` gates select changed code paths, while `rustc_clean` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
harness flags `compile-flags: -Z query-dep-graph -O`, `[bpass1]compile-flags: -Zincremental-ignore-spans`, `[bpass2]compile-flags: -Zincremental-ignore-spans`, `[bpass3]compile-flags: -Zincremental-ignore-spans`.

## Integration Points
incremental test harness revisions and query dependency graph checks; `#[rustc_clean]` / `#[rustc_dirty]` query-state assertions.

## Risks
query names and invalidation boundaries are compiler-internal and can shift; revision-gated code must remain synchronized across passes.

## Test/Build Signals
Harness directives/signals: `revisions: bpass1 bpass2 bpass3 bpass4 bpass5 bpass6`, `compile-flags: -Z query-dep-graph -O`, `[bpass1]compile-flags: -Zincremental-ignore-spans`, `[bpass2]compile-flags: -Zincremental-ignore-spans`, `[bpass3]compile-flags: -Zincremental-ignore-spans`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Z query-dep-graph -O`; `revisions: bpass1 bpass2 bpass3 bpass4 bpass5 bpass6`; `ignore-backends: gcc`; `#[rustc_clean]` cache assertions.
