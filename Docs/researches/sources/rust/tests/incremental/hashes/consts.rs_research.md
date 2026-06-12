# Research: sources/rust/tests/incremental/hashes/consts.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation hash stability coverage for `consts`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: This test case tests the incremental compilation hash (ICH) implementation | for consts. | The general pattern followed here is: Change one thing between rev1 and rev2 | and make sure that the hash has changed, then change nothing between rev2 and.

## Important APIs/Data Structures
consts: `CONST_VISIBILITY`, `CONST_VISIBILITY`, `CONST_CHANGE_TYPE_1`, `CONST_CHANGE_TYPE_1`, `CONST_CHANGE_TYPE_2`, `CONST_CHANGE_TYPE_2`, `CONST_CHANGE_VALUE_1`, `CONST_CHANGE_VALUE_2`, `CONST_CHANGE_VALUE_3`, `CONST_CHANGE_VALUE_4`, `CONST_CHANGE_TYPE_INDIRECTLY_1`, `CONST_CHANGE_TYPE_INDIRECTLY_2`; structs: `ReferencedType1`, `ReferencedType2`; modules: `const_change_type_indirectly`.
Key attributes include `#![allow(warnings)]`, `#![feature(rustc_attrs)]`, `#![crate_type="rlib"]`, `#[rustc_clean(cfg="bpass2", except="opt_hir_owner_nodes")]`, `#[rustc_clean(cfg="bpass3")]`, `#[rustc_clean(cfg="bpass2", except="opt_hir_owner_nodes,type_of")]`.

## Control Flow
The harness compiles the crate across 3 revision(s) (`bpass1`, `bpass2`, `bpass3`). `cfg` gates select changed code paths, while `rustc_clean` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `use super::ReferencedType1 as Type`, `use super::ReferencedType2 as Type`; harness flags `compile-flags: -Z query-dep-graph -O`.

## Integration Points
incremental test harness revisions and query dependency graph checks; `#[rustc_clean]` / `#[rustc_dirty]` query-state assertions.

## Risks
query names and invalidation boundaries are compiler-internal and can shift; revision-gated code must remain synchronized across passes; const-generic/type-system changes can alter dependency hashing.

## Test/Build Signals
Harness directives/signals: `revisions: bpass1 bpass2 bpass3`, `compile-flags: -Z query-dep-graph -O`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Z query-dep-graph -O`; `revisions: bpass1 bpass2 bpass3`; `ignore-backends: gcc`; `#[rustc_clean]` cache assertions.
