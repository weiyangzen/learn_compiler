# Research: sources/rust/tests/incremental/change_symbol_export_status.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental recompilation coverage for source change scenario `change_symbol_export_status`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: This test case makes sure that a change in symbol visibility is detected by | our dependency tracking. We do this by changing a module's visibility to | `private` in rpass2, causing the contained function to go from `default` to | `hidden` visibility..

## Important APIs/Data Structures
modules: `mod1`, `mod1`, `mod2`; functions: `foo`, `foo`, `bar`, `main`.
Key attributes include `#![feature(rustc_attrs)]`, `#![rustc_partition_reused(module = "change_symbol_export_status-mod1", cfg = "rpass2")]`, `#![rustc_partition_reused(module = "change_symbol_export_status-mod2", cfg = "rpass2")]`, `#![rustc_partition_reused(module = "change_symbol_export_status-mod1", cfg = "rpass4")]`, `#![rustc_partition_reused(module = "change_symbol_export_status-mod2", cfg = "rpass4")]`.

## Control Flow
The harness compiles the crate across 4 revision(s) (`rpass1`, `rpass2`, `rpass3`, `rpass4`). `cfg` gates select changed code paths, while `rustc_partition_reused` records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
harness flags `compile-flags: -Zquery-dep-graph`, `[rpass1]compile-flags: -Zincremental-ignore-spans`, `[rpass2]compile-flags: -Zincremental-ignore-spans`.

## Integration Points
incremental test harness revisions and query dependency graph checks; codegen partition reuse/codegen assertions.

## Risks
revision-gated code must remain synchronized across passes.

## Test/Build Signals
Harness directives/signals: `revisions: rpass1 rpass2 rpass3 rpass4`, `compile-flags: -Zquery-dep-graph`, `[rpass1]compile-flags: -Zincremental-ignore-spans`, `[rpass2]compile-flags: -Zincremental-ignore-spans`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Zquery-dep-graph`; `revisions: rpass1 rpass2 rpass3 rpass4`; `ignore-backends: gcc`; partition reuse assertions.
