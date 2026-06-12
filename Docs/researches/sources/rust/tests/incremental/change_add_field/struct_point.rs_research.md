# Research: sources/rust/tests/incremental/change_add_field/struct_point.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental recompilation coverage for source change scenario `struct_point`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Test where we change a type definition by adding a field.  Fns with | this type in their signature are recompiled, as are their callers. | Fns with that type used only in their body are also recompiled, but | their callers are not..

## Important APIs/Data Structures
modules: `point`, `fn_with_type_in_sig`, `call_fn_with_type_in_sig`, `fn_with_type_in_body`, `call_fn_with_type_in_body`, `fn_make_struct`, `fn_read_field`, `fn_write_field`; structs: `Point`, `Point`; functions: `origin`, `total`, `x`, `boop`, `bip`, `boop`, `bip`, `make_origin`, `get_x`, `inc_x`.
Key attributes include `#![feature(rustc_attrs)]`, `#![allow(dead_code)]`, `#![crate_type = "rlib"]`, `#![rustc_partition_codegened(module="struct_point-point", cfg="bpass2")]`, `#![rustc_partition_codegened(module="struct_point-fn_with_type_in_sig", cfg="bpass2")]`, `#![rustc_partition_codegened(module="struct_point-call_fn_with_type_in_sig", cfg="bpass2")]`, `#![rustc_partition_codegened(module="struct_point-fn_with_type_in_body", cfg="bpass2")]`, `#![rustc_partition_codegened(module="struct_point-fn_make_struct", cfg="bpass2")]`, `#![rustc_partition_codegened(module="struct_point-fn_read_field", cfg="bpass2")]`, `#![rustc_partition_codegened(module="struct_point-fn_write_field", cfg="bpass2")]`, `#![rustc_partition_reused(module="struct_point-call_fn_with_type_in_body", cfg="bpass2")]`, `#[rustc_clean(except="typeck_root,fn_sig,optimized_mir", cfg="bpass2")]`, and 2 more.

## Control Flow
The harness compiles the crate across 2 revision(s) (`bpass1`, `bpass2`). `cfg` gates select changed code paths, while `rustc_clean`, `rustc_partition_reused`, `rustc_partition_codegened` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `use point::Point`, `use fn_with_type_in_sig`, `use fn_with_type_in_body`; harness flags `compile-flags: -Z query-dep-graph`.

## Integration Points
incremental test harness revisions and query dependency graph checks; `#[rustc_clean]` / `#[rustc_dirty]` query-state assertions; codegen partition reuse/codegen assertions.

## Risks
query names and invalidation boundaries are compiler-internal and can shift; revision-gated code must remain synchronized across passes.

## Test/Build Signals
Harness directives/signals: `revisions: bpass1 bpass2`, `compile-flags: -Z query-dep-graph`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Z query-dep-graph`; `revisions: bpass1 bpass2`; `ignore-backends: gcc`; `#[rustc_clean]` cache assertions; partition reuse assertions; partition codegen assertions.
