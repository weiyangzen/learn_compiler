# Research: sources/rust/tests/codegen-llvm/async-closure-debug.rs

## Purpose

`sources/rust/tests/codegen-llvm/async-closure-debug.rs` is a LLVM IR codegen compiletest fixture. Just make sure that async closures don't ICE. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `async_closure_test`, `main`. The file carries 3 FileCheck-style expectation lines; prefixes `CHECK-DAG`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `async_closure_test`, `main`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `async_closure_test`, `main` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C debuginfo=2`; `edition: 2018`; `ignore-msvc`. The file carries 3 FileCheck-style expectation lines; prefixes `CHECK-DAG`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
