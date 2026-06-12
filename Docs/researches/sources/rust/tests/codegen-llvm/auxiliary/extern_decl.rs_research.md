# Research: sources/rust/tests/codegen-llvm/auxiliary/extern_decl.rs

## Purpose

`sources/rust/tests/codegen-llvm/auxiliary/extern_decl.rs` is a LLVM IR codegen compiletest fixture. Auxiliary crate that exports a function and static. Both always evaluate to `71`. We force mutability on the static to prevent it from being inlined as constant.

## Important APIs/Data Structures

Functions/entry points: `extern_fn`. Constants/statics: `extern_static`. Crate attributes/features: `crate_type = "lib"`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `extern_fn`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `extern_fn` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

No explicit compiletest directives are embedded in the file; it relies on the surrounding test suite defaults. There are no direct FileCheck expectations in this source; success is primarily compile/build completion or use by dependent tests. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
