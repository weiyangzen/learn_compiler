# Research: sources/rust/tests/incremental/change_crate_dep_kind.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental recompilation coverage for source change scenario `change_crate_dep_kind`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Test that we detect changes to the `dep_kind` query. If the change is not | detected then -Zincremental-verify-ich will trigger an assertion. | FIXME(#62277): could be check-pass? | Turn the panic_unwind crate from an explicit into an implicit query:.

## Important APIs/Data Structures
functions: `main`.
Key attributes include `#![cfg_attr(bpass1, feature(panic_unwind))]`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`bpass1`, `bpass2`). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `extern crate panic_unwind`; harness flags `compile-flags: -Z query-dep-graph -Cpanic=unwind`.

## Integration Points
incremental test harness revisions and query dependency graph checks.

## Risks
revision-gated code must remain synchronized across passes.

## Test/Build Signals
Harness directives/signals: `needs-unwind`, `revisions: bpass1 bpass2`, `compile-flags: -Z query-dep-graph -Cpanic=unwind`, `needs-unwind`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Z query-dep-graph -Cpanic=unwind`; `revisions: bpass1 bpass2`; `ignore-backends: gcc`.
