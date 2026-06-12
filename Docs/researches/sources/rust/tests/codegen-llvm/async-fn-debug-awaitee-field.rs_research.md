# Research: sources/rust/tests/codegen-llvm/async-fn-debug-awaitee-field.rs

## Purpose

`sources/rust/tests/codegen-llvm/async-fn-debug-awaitee-field.rs` is a LLVM IR codegen compiletest fixture. This test makes sure that the coroutine field capturing the awaitee in a `.await` expression is called `__awaitee` in debuginfo. This name must not be changed since debuggers and debugger extensions rely on the field having this name. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `async_fn_test`, `foo`. Crate attributes/features: `crate_type = "lib"`. The file carries 8 FileCheck-style expectation lines; prefixes `NONMSVC`, `MSVC`, `CHECK`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `async_fn_test`, `foo`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `async_fn_test`, `foo` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions.

## Test/Build Signals

Compiletest directives include: `revisions: MSVC NONMSVC`; `[MSVC] only-msvc`; `[NONMSVC] ignore-msvc`; `compile-flags: -C debuginfo=2 -Copt-level=0`; `edition: 2018`. The file carries 8 FileCheck-style expectation lines; prefixes `NONMSVC`, `MSVC`, `CHECK`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
