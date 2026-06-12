# Research: sources/rust/tests/incremental/decl_macro.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `decl_macro`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: issue#112680.

## Important APIs/Data Structures
traits: `T`; type aliass: `Key`, `Key`; functions: `index_from_key`, `index_from_key`, `main`; structs: `Test`, `Test`.
Key attributes include `#![feature(decl_macro)]`.

## Control Flow
The harness compiles the crate across 2 revision(s) (`rpass1`, `rpass2`). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
self-contained test fixture with no explicit imports beyond the Rust prelude/test harness.

## Integration Points
incremental test harness revisions and query dependency graph checks.

## Risks
revision-gated code must remain synchronized across passes.

## Test/Build Signals
Harness directives/signals: `revisions: rpass1 rpass2`, `ignore-backends: gcc`.
Expected validation signals include `revisions: rpass1 rpass2`; `ignore-backends: gcc`.
