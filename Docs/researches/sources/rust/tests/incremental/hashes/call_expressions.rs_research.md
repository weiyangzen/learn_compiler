# Research: sources/rust/tests/incremental/hashes/call_expressions.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation hash stability coverage for `call_expressions`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: This test case tests the incremental compilation hash (ICH) implementation | for function and method call expressions. | The general pattern followed here is: Change one thing between rev1 and rev2 | and make sure that the hash has changed, then change nothing between rev2 and.

## Important APIs/Data Structures
functions: `callee1`, `callee2`, `change_callee_function`, `change_callee_function`, `change_argument_function`, `change_argument_function`, `change_callee_indirectly_function`, `method1`, `method2`, `change_callee_method`, `change_callee_method`, `change_argument_method`, and 9 more; modules: `change_callee_indirectly_function`, `change_ufcs_callee_indirectly`; structs: `Struct`, `Struct2`.
Key attributes include `#![allow(warnings)]`, `#![feature(rustc_attrs)]`, `#![crate_type="rlib"]`, `#[rustc_clean(cfg="bpass2", except="opt_hir_owner_nodes,optimized_mir,typeck_root")]`, `#[rustc_clean(cfg="bpass3")]`, `#[rustc_clean(cfg="bpass5", except="opt_hir_owner_nodes,optimized_mir,typeck_root")]`, `#[rustc_clean(cfg="bpass6")]`, `#[rustc_clean(cfg="bpass2", except="opt_hir_owner_nodes,optimized_mir")]`, `#[rustc_clean(cfg="bpass5", except="opt_hir_owner_nodes,optimized_mir")]`, `#[rustc_clean(except="opt_hir_owner_nodes,typeck_root", cfg="bpass2")]`, `#[rustc_clean(except="opt_hir_owner_nodes,typeck_root", cfg="bpass5")]`.

## Control Flow
The harness compiles the crate across 6 revision(s) (`bpass1`, `bpass2`, `bpass3`, `bpass4`, `bpass5`, `bpass6`). `cfg` gates select changed code paths, while `rustc_clean` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `use super::callee1 as callee`, `use super::callee2 as callee`, `use super::Struct as Struct`, `use super::Struct2 as Struct`; harness flags `compile-flags: -Z query-dep-graph -O`, `[bpass1]compile-flags: -Zincremental-ignore-spans`, `[bpass2]compile-flags: -Zincremental-ignore-spans`, `[bpass3]compile-flags: -Zincremental-ignore-spans`.

## Integration Points
incremental test harness revisions and query dependency graph checks; `#[rustc_clean]` / `#[rustc_dirty]` query-state assertions.

## Risks
query names and invalidation boundaries are compiler-internal and can shift; revision-gated code must remain synchronized across passes.

## Test/Build Signals
Harness directives/signals: `revisions: bpass1 bpass2 bpass3 bpass4 bpass5 bpass6`, `compile-flags: -Z query-dep-graph -O`, `[bpass1]compile-flags: -Zincremental-ignore-spans`, `[bpass2]compile-flags: -Zincremental-ignore-spans`, `[bpass3]compile-flags: -Zincremental-ignore-spans`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Z query-dep-graph -O`; `revisions: bpass1 bpass2 bpass3 bpass4 bpass5 bpass6`; `ignore-backends: gcc`; `#[rustc_clean]` cache assertions.
