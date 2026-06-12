# Research: sources/rust/tests/incremental/commandline-args.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `commandline-args`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Test that changing a tracked commandline argument invalidates | the cache while changing an untracked one doesn't. | Between revisions 1 and 2, we are changing the debuginfo-level, which should | invalidate the cache. Between revisions 2 and 3, we are adding `--diagnostic-width`.

## Important APIs/Data Structures
functions: `main`.
Key attributes include `#![feature(rustc_attrs)]`, `#![rustc_partition_codegened(module="commandline_args", cfg="rpass2")]`, `#![rustc_partition_reused(module="commandline_args", cfg="rpass3")]`, `#![rustc_partition_codegened(module="commandline_args", cfg="rpass4")]`, `#![rustc_partition_reused(module="commandline_args", cfg="rpass5")]`.

## Control Flow
The harness compiles the crate across 5 revision(s) (`rpass1`, `rpass2`, `rpass3`, `rpass4`, `rpass5`). `cfg` gates select changed code paths, while `rustc_partition_reused`, `rustc_partition_codegened` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
harness flags `compile-flags: -Z query-dep-graph`.

## Integration Points
incremental test harness revisions and query dependency graph checks; codegen partition reuse/codegen assertions.

## Risks
incremental cache behavior can change when compiler partitioning or dependency tracking changes.

## Test/Build Signals
Harness directives/signals: `revisions:rpass1 rpass2 rpass3 rpass4 rpass5`, `compile-flags: -Z query-dep-graph`, `[rpass1] compile-flags: -C debuginfo=0`, `[rpass2] compile-flags: -C debuginfo=2`, `[rpass3] compile-flags: -C debuginfo=2 --diagnostic-width=80`, `[rpass4] compile-flags: -C debuginfo=2 --diagnostic-width=80 --remap-path-prefix=/home/bors/r=src`, `[rpass5] compile-flags: -C debuginfo=2 --diagnostic-width=80 --remap-path-prefix=/home/bors/r=src -Zunstable-options`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Z query-dep-graph`; `revisions:rpass1 rpass2 rpass3 rpass4 rpass5`; `ignore-backends: gcc`; partition reuse assertions; partition codegen assertions.
