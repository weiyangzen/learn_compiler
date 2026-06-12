# Research: sources/rust/tests/codegen-llvm/c-variadic-va-end.rs

## Purpose

`sources/rust/tests/codegen-llvm/c-variadic-va-end.rs` is a LLVM IR codegen compiletest fixture. We expect one call to the LLVM va_end from our desugaring of `...`. The `Drop` implementation should only call the rust va_end intrinsic, which is a no-op. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `g`, `f`. Crate attributes/features: `feature(c_variadic)`, `crate_type = "lib"`. The file carries 3 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-NOT`; notable checked labels/symbols `call`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `g`, `f`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are the compiletest-provided `minicore` crate.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `g`, `f` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `compile-flags: -Copt-level=3`. The file carries 3 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-NOT`; notable checked labels/symbols `call`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
