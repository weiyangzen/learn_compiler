# Research: sources/rust/tests/incremental/const-generics/change-const-param-type.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation coverage for const-generic scenario `change-const-param-type`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: We want to verify that all goes well when the value of the const argument change. | To avoid modifying `main`'s HIR, we use a separate constant, and use `{ FOO_ARG + 1 }` | inside the body to keep having an `AnonConst` to compute..

## Important APIs/Data Structures
enums: `Foo`; functions: `foo`, `foo`, `changing_method`, `changing_method`, `main`; structs: `Bar`, `Bar2`, `Bar3`, `ChangingStruct`, `ChangingStruct`, `S`; consts: `FOO_ARG`.

## Control Flow
The harness compiles the crate across 3 revision(s) (`rpass1`, `rpass2`, `rpass3`). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
harness flags `compile-flags: -Zincremental-ignore-spans`.

## Integration Points
incremental test harness revisions and query dependency graph checks.

## Risks
revision-gated code must remain synchronized across passes; const-generic/type-system changes can alter dependency hashing.

## Test/Build Signals
Harness directives/signals: `revisions: rpass1 rpass2 rpass3`, `compile-flags: -Zincremental-ignore-spans`, `ignore-backends: gcc`.
Expected validation signals include `compile-flags: -Zincremental-ignore-spans`; `revisions: rpass1 rpass2 rpass3`; `ignore-backends: gcc`.
