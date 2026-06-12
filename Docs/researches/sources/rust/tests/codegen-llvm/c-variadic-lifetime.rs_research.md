# Research: sources/rust/tests/codegen-llvm/c-variadic-lifetime.rs

## Purpose

`sources/rust/tests/codegen-llvm/c-variadic-lifetime.rs` is a LLVM IR codegen compiletest fixture. Check that `%args` explicitly has its lifetime start and end. Being explicit can improve instruction and register selection, see e.g. https://github.com/rust-lang/rust/pull/144549 It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `variadic`. Crate attributes/features: `feature(c_variadic)`, `crate_type = "lib"`. The file carries 4 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `call`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `variadic`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are the compiletest-provided `minicore` crate.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `variadic` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `compile-flags: -Copt-level=3`. The file carries 4 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `call`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
