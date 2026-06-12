# Research: sources/rust/tests/incremental/change_pub_inherent_method_sig/struct_point.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental recompilation coverage for source change scenario `struct_point`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Test where we change the *signature* of a public, inherent method. | These are expected to require codegen. | A fn item that calls the method that was changed | A fn item that calls a method that was not changed.

## Important APIs/Data Structures
modules: `point`, `fn_calls_changed_method`, `fn_calls_another_method`, `fn_make_struct`, `fn_read_field`, `fn_write_field`; structs: `Point`; functions: `distance_from_point`, `distance_from_point`, `x`, `check`, `check`, `make_origin`, `get_x`, `inc_x`; consts: `ORIGIN`.
Key attributes include `#![crate_type = "rlib"]`, `#![feature(rustc_attrs)]`, `#![allow(dead_code)]`, `#![rustc_partition_codegened(module="struct_point-point", cfg="bpass2")]`, `#![rustc_partition_codegened(module="struct_point-fn_calls_changed_method", cfg="bpass2")]`, `#![rustc_partition_reused(module="struct_point-fn_calls_another_method", cfg="bpass2")]`, `#![rustc_partition_reused(module="struct_point-fn_make_struct", cfg="bpass2")]`, `#![rustc_partition_reused(module="struct_point-fn_read_field", cfg="bpass2")]`, `#![rustc_partition_reused(module="struct_point-fn_write_field", cfg="bpass2")]`, `#[rustc_clean(except="typeck_root,optimized_mir", cfg="bpass2")]`, `#[rustc_clean(cfg="bpass2")]`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`bpass1`, `bpass2`). `cfg` gates select changed code paths, while `rustc_clean`, `rustc_partition_reused`, `rustc_partition_codegened` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `use point::Point`; harness flags `compile-flags: -Z query-dep-graph`.

## Integration Points
incremental test harness revisions and query dependency graph checks; `#[rustc_clean]` / `#[rustc_dirty]` query-state assertions; codegen partition reuse/codegen assertions.

## Risks
query names and invalidation boundaries are compiler-internal and can shift; revision-gated code must remain synchronized across passes; const-generic/type-system changes can alter dependency hashing.

## Test/Build Signals
Harness directives/signals: `revisions: bpass1 bpass2`, `compile-flags: -Z query-dep-graph`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Z query-dep-graph`; `revisions: bpass1 bpass2`; `ignore-backends: gcc`; `#[rustc_clean]` cache assertions; partition reuse assertions; partition codegen assertions.
