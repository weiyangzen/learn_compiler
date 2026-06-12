# Research: sources/rust/tests/incremental/change_implementation_cross_crate/auxiliary/a.rs

## Purpose
This file is a focused Rust compiler test fixture for auxiliary crate/module used by an incremental compilation scenario for `a`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.

## Important APIs/Data Structures
functions: `foo`, `foo`, `bar`, `bar_impl`, `bar_impl`.
Key attributes include `#![allow(warnings)]`, `#![crate_type = "rlib"]`.

## Control Flow
The harness compiles the crate across one or more revision(s). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
self-contained test fixture with no explicit imports beyond the Rust prelude/test harness.

## Integration Points
incremental test harness revisions and query dependency graph checks; cross-crate auxiliary build linkage.

## Risks
revision-gated code must remain synchronized across passes.

## Test/Build Signals
Harness directives/signals: No `//@` harness directives are present in this file.
Expected validation signals include successful compiletest execution and any inline diagnostics.
