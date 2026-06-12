# Research: sources/rust/tests/incremental/const-generics/change-const-param-gat.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation coverage for const-generic scenario `change-const-param-gat`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: This test unsures that with_opt_const_param returns the | def_id of the N param in the Foo::Assoc GAT..

## Important APIs/Data Structures
traits: `Foo`; type aliass: `Assoc`, `Assoc`; functions: `foo`, `foo`, `main`.

## Control Flow
The harness compiles the crate across 3 revision(s) (`rpass1`, `rpass2`, `rpass3`). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
harness flags `compile-flags: -Zincremental-ignore-spans`.

## Integration Points
incremental test harness revisions and query dependency graph checks.

## Risks
const-generic/type-system changes can alter dependency hashing.

## Test/Build Signals
Harness directives/signals: `revisions: rpass1 rpass2 rpass3`, `compile-flags: -Zincremental-ignore-spans`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Zincremental-ignore-spans`; `revisions: rpass1 rpass2 rpass3`; `ignore-backends: gcc`.
