# Research: sources/rust/tests/incremental/cache_file_headers.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `cache_file_headers`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: This test case makes sure that the compiler does not try to re-use anything | from the incremental compilation cache if the cache was produced by a | different compiler version. This is tested by artificially forcing the | emission of a different compiler version in the header of rpass1 artifacts,.

## Important APIs/Data Structures
functions: `main`.
Key attributes include `#![feature(rustc_attrs)]`, `#![rustc_partition_codegened(module="cache_file_headers", cfg="rpass2")]`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`rpass1`, `rpass2`). `cfg` gates select changed code paths, while `rustc_partition_codegened` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
harness flags `compile-flags: -Z query-dep-graph`.

## Integration Points
incremental test harness revisions and query dependency graph checks; codegen partition reuse/codegen assertions.

## Risks
incremental cache behavior can change when compiler partitioning or dependency tracking changes.

## Test/Build Signals
Harness directives/signals: `[rpass1] rustc-env:RUSTC_FORCE_RUSTC_VERSION="l33t haxx0r rustc 2.1 LTS"`, `revisions:rpass1 rpass2`, `compile-flags: -Z query-dep-graph`.
Expected validation signals include `compile-flags: -Z query-dep-graph`; `revisions:rpass1 rpass2`; partition codegen assertions.
