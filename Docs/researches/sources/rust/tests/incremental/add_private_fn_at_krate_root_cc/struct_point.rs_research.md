# Research: sources/rust/tests/incremental/add_private_fn_at_krate_root_cc/struct_point.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental recompilation coverage for source change scenario `struct_point`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Test where we add a private item into the root of an external. | crate. This should not cause anything we use to be invalidated. | Regression test for #36168. | A fn item that calls (public) methods on `Point` from the same impl.

## Important APIs/Data Structures
modules: `fn_calls_methods_in_same_impl`, `fn_calls_free_fn`, `fn_make_struct`, `fn_read_field`, `fn_write_field`; functions: `check`, `check`, `make_origin`, `get_x`, `inc_x`.
Key attributes include `#![feature(rustc_attrs)]`, `#![allow(dead_code)]`, `#![crate_type = "rlib"]`, `#![rustc_partition_reused(module="struct_point-fn_calls_methods_in_same_impl", cfg="bpass2")]`, `#![rustc_partition_reused(module="struct_point-fn_calls_free_fn", cfg="bpass2")]`, `#![rustc_partition_reused(module="struct_point-fn_read_field", cfg="bpass2")]`, `#![rustc_partition_reused(module="struct_point-fn_write_field", cfg="bpass2")]`, `#![rustc_partition_reused(module="struct_point-fn_make_struct", cfg="bpass2")]`, `#[rustc_clean(cfg="bpass2")]`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`bpass1`, `bpass2`). `cfg` gates select changed code paths, while `rustc_clean`, `rustc_partition_reused` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `use point::Point`, `use point::{self, Point}`, `extern crate point`; auxiliary builds `aux-build:point.rs`; harness flags `compile-flags: -Z query-dep-graph`.

## Integration Points
incremental test harness revisions and query dependency graph checks; `#[rustc_clean]` / `#[rustc_dirty]` query-state assertions; codegen partition reuse/codegen assertions; cross-crate auxiliary build linkage.

## Risks
query names and invalidation boundaries are compiler-internal and can shift.

## Test/Build Signals
Harness directives/signals: `revisions: bpass1 bpass2`, `compile-flags: -Z query-dep-graph`, `aux-build:point.rs`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Z query-dep-graph`; `revisions: bpass1 bpass2`; `aux-build:point.rs`; `ignore-backends: gcc`; `#[rustc_clean]` cache assertions; partition reuse assertions.
