# Research: sources/rust/tests/incremental/hashes/enum_constructors.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation hash stability coverage for `enum_constructors`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: This test case tests the incremental compilation hash (ICH) implementation | for struct constructor expressions. | The general pattern followed here is: Change one thing between rev1 and rev2 | and make sure that the hash has changed, then change nothing between rev2 and.

## Important APIs/Data Structures
enums: `Enum`, `Enum2`, `Clike`, `Clike2`; functions: `change_field_value_struct_like`, `change_field_value_struct_like`, `change_field_order_struct_like`, `change_field_order_struct_like`, `change_constructor_path_struct_like`, `change_constructor_path_struct_like`, `change_constructor_variant_struct_like`, `change_constructor_variant_struct_like`, `function`, `function`, `change_field_value_tuple_like`, `change_field_value_tuple_like`, and 12 more; modules: `change_constructor_path_indirectly_struct_like`, `change_constructor_variant_indirectly_struct_like`, `change_constructor_path_indirectly_tuple_like`, `change_constructor_variant_indirectly_tuple_like`, `change_constructor_path_indirectly_c_like`, `change_constructor_variant_indirectly_c_like`.
Key attributes include `#![allow(warnings)]`, `#![feature(rustc_attrs)]`, `#![crate_type="rlib"]`, `#[rustc_clean(cfg="bpass2", except="opt_hir_owner_nodes,optimized_mir")]`, `#[rustc_clean(cfg="bpass3")]`, `#[rustc_clean(cfg="bpass5", except="opt_hir_owner_nodes,optimized_mir")]`, `#[rustc_clean(cfg="bpass6")]`, `#[rustc_clean(cfg="bpass2", except="opt_hir_owner_nodes,typeck_root")]`, `#[rustc_clean(cfg="bpass5", except="opt_hir_owner_nodes,typeck_root")]`, `#[rustc_clean(cfg="bpass2", except="opt_hir_owner_nodes")]`, `#[rustc_clean(cfg="bpass5", except="opt_hir_owner_nodes")]`, `#[rustc_clean(cfg="bpass2", except="fn_sig,opt_hir_owner_nodes,optimized_mir,typeck_root")]`, and 4 more.

## Control Flow
The harness compiles the crate across 6 revision(s) (`bpass1`, `bpass2`, `bpass3`, `bpass4`, `bpass5`, `bpass6`). `cfg` gates select changed code paths, while `rustc_clean` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `use super::Enum as TheEnum`, `use super::Enum2 as TheEnum`, `use super::Enum2`, `use super::Enum2::Struct as Variant`, `use super::Enum2::Struct2 as Variant`, `use super::Enum2::Tuple as Variant`, `use super::Enum2::Tuple2 as Variant`, `use super::Clike as TheEnum`; harness flags `compile-flags: -Z query-dep-graph -O`, `[bpass1]compile-flags: -Zincremental-ignore-spans`, `[bpass2]compile-flags: -Zincremental-ignore-spans`, `[bpass3]compile-flags: -Zincremental-ignore-spans`.

## Integration Points
incremental test harness revisions and query dependency graph checks; `#[rustc_clean]` / `#[rustc_dirty]` query-state assertions.

## Risks
query names and invalidation boundaries are compiler-internal and can shift; revision-gated code must remain synchronized across passes; const-generic/type-system changes can alter dependency hashing.

## Test/Build Signals
Harness directives/signals: `revisions: bpass1 bpass2 bpass3 bpass4 bpass5 bpass6`, `compile-flags: -Z query-dep-graph -O`, `[bpass1]compile-flags: -Zincremental-ignore-spans`, `[bpass2]compile-flags: -Zincremental-ignore-spans`, `[bpass3]compile-flags: -Zincremental-ignore-spans`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Z query-dep-graph -O`; `revisions: bpass1 bpass2 bpass3 bpass4 bpass5 bpass6`; `ignore-backends: gcc`; `#[rustc_clean]` cache assertions.
