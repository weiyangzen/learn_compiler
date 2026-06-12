# Research: sources/rust/tests/incremental/foreign.rs

## Purpose
This file is a focused Rust compiler test fixture for incremental compilation regression coverage for `foreign`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Test what happens we save incremental compilation state that makes | use of foreign items. This used to ICE (#34991). | strlen is provided either by an external library or compiler-builtins as a fallback.

## Important APIs/Data Structures
modules: `mlibc`; functions: `strlen`, `strlen`, `main`.

## Control Flow
The harness compiles the crate across 1 revision(s) (`rpass1`). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `use std::ffi::CString`; uses standard library collections/sync/runtime types.

## Integration Points
incremental test harness revisions and query dependency graph checks.

## Risks
const-generic/type-system changes can alter dependency hashing.

## Test/Build Signals
Harness directives/signals: `revisions: rpass1`.
Expected validation signals include `revisions: rpass1`.
