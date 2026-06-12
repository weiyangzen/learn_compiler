# Research: sources/rust/tests/codegen-llvm/async-fn-debug-msvc.rs

## Purpose

`sources/rust/tests/codegen-llvm/async-fn-debug-msvc.rs` is a LLVM IR codegen compiletest fixture. Verify debuginfo for coroutines: - Each variant points to the file and line of its yield point - The discriminants are marked artificial - Other fields are not marked artificial For brevity, we only check the struct name and members of the last variant. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `foo`, `async_fn_test`, `main`. The file carries 32 FileCheck-style expectation lines; prefixes `FIXME`, `CHECK-DAG`, `CHECK`, `CHECK-SAME`, `CHECK-NOT`; notable checked labels/symbols `file`, `flags`, `baseType`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `foo`, `async_fn_test`, `main`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `foo`, `async_fn_test`, `main` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C debuginfo=2`; `edition: 2018`; `only-msvc`. The file carries 32 FileCheck-style expectation lines; prefixes `FIXME`, `CHECK-DAG`, `CHECK`, `CHECK-SAME`, `CHECK-NOT`; notable checked labels/symbols `file`, `flags`, `baseType`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
