# Research: sources/rust/tests/run-make/simd-ffi/rmake.rs

## Purpose
It drives `simd-ffi` with `rustc`, `cc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 79 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{llvm_components_contain, rustc}`.
- Macro invocations visible in the file include `vec!`, `format!`, `panic!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`.
- Command builders are configured through chained calls such as `target`, `emit`, `input`, `arg`, `run`.
- The scripted flow references listed local inputs: `simd.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/simd-ffi/simd.rs`.
- Rust imports/extern crates: `run_make_support::{llvm_components_contain, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file is the orchestration point for `simd-ffi` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `simd.rs`.
- It participates in linker selection or link-artifact validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
