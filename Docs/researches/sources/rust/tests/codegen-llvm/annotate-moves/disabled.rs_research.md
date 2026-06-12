# Research: sources/rust/tests/codegen-llvm/annotate-moves/disabled.rs

## Purpose

`sources/rust/tests/codegen-llvm/annotate-moves/disabled.rs` is a LLVM IR codegen compiletest fixture. Test that move/copy operations are NOT annotated when the flag is disabled Should NOT be annotated when flag is disabled Verify that no compiler_move or compiler_copy annotations exist anywhere It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `clone`, `test_large_copy_no_annotation`, `test_large_move_no_annotation`. Types/data structures: `struct LargeStruct`. Crate attributes/features: `crate_type = "lib"`. The file carries 8 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`; notable checked labels/symbols `compiler_copy`, `disabled`, `compiler_move`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `clone`, `test_large_copy_no_annotation`, `test_large_move_no_annotation`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `clone`, `test_large_copy_no_annotation`, `test_large_move_no_annotation` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Zannotate-moves=no -Copt-level=0 -g`. The file carries 8 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`; notable checked labels/symbols `compiler_copy`, `disabled`, `compiler_move`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
