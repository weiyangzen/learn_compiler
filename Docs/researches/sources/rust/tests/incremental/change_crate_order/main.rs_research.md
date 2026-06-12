# Research: sources/rust/tests/incremental/change_crate_order/main.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental recompilation coverage for source change scenario `main`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: ? #[rustc_clean(label="typeck_root", cfg="rpass2")].

## Important APIs/Data Structures
functions: `main`.
Key attributes include `#![feature(rustc_attrs)]`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`rpass1`, `rpass2`). `cfg` gates select changed code paths, while `rustc_clean` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `use a::A`, `use b::B`, `extern crate a`, `extern crate b`; auxiliary builds `aux-build:a.rs`, `aux-build:b.rs`.

## Integration Points
incremental test harness revisions and query dependency graph checks; `#[rustc_clean]` / `#[rustc_dirty]` query-state assertions; cross-crate auxiliary build linkage.

## Risks
query names and invalidation boundaries are compiler-internal and can shift; revision-gated code must remain synchronized across passes.

## Test/Build Signals
Harness directives/signals: `aux-build:a.rs`, `aux-build:b.rs`, `revisions:rpass1 rpass2`, `ignore-backends: gcc`.
Expected validation signals include `revisions:rpass1 rpass2`; `aux-build:a.rs` plus 1 more; `ignore-backends: gcc`; `#[rustc_clean]` cache assertions.
