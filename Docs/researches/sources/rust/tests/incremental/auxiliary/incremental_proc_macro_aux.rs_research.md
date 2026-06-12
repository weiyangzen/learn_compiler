# Research: sources/rust/tests/incremental/auxiliary/incremental_proc_macro_aux.rs

## Purpose
This file is a focused Rust compiler test fixture for auxiliary crate/module used by an incremental compilation scenario for `incremental_proc_macro_aux`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Add a function to shift DefIndex of registrar function.

## Important APIs/Data Structures
functions: `foo`, `derive`.
Key attributes include `#[proc_macro_derive(IncrementalMacro)]`.

## Control Flow
The harness compiles the crate across one or more revision(s). `cfg` gates select changed code paths, while the compile result records whether dependency nodes or codegen partitions are reused or invalidated.

## Dependencies
imports `use proc_macro::TokenStream`, `extern crate proc_macro`; uses `proc_macro` APIs.

## Integration Points
incremental test harness revisions and query dependency graph checks; cross-crate auxiliary build linkage.

## Risks
revision-gated code must remain synchronized across passes; proc-macro expansion and metadata caching add cross-crate sensitivity.

## Test/Build Signals
Harness directives/signals: No `//@` harness directives are present in this file.
Expected validation signals include successful compiletest execution and any inline diagnostics.
