# Research: sources/rust/tests/incremental/change_name_of_static_in_fn.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental recompilation coverage for source change scenario `change_name_of_static_in_fn`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: See issue #57692..

## Important APIs/Data Structures
functions: `main`; statics: `map`, `MAP`.
Key attributes include `#![allow(warnings)]`.

## Control Flow
The harness compiles the crate across 3 revision(s) (`rpass1`, `rpass2`, `rpass3`). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
self-contained test fixture with no explicit imports beyond the Rust prelude/test harness.

## Integration Points
incremental test harness revisions and query dependency graph checks.

## Risks
revision-gated code must remain synchronized across passes.

## Test/Build Signals
Harness directives/signals: `revisions:rpass1 rpass2 rpass3`, `ignore-backends: gcc`.
Expected validation signals include `revisions:rpass1 rpass2 rpass3`; `ignore-backends: gcc`.
