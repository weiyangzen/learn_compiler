# Research: sources/rust/tests/codegen-llvm/annotate-moves/size-limit.rs

## Purpose

`sources/rust/tests/codegen-llvm/annotate-moves/size-limit.rs` is a LLVM IR codegen compiletest fixture. Test that custom size limits work correctly Should NOT be annotated since 99 < 100 Should NOT be annotated The scope for no-annotated is clone function itself Clone itself is copy, but return is move. Assignment is move Clone itself is copy, but return is move. Assignment is move It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `clone`, `test_99_copy`, `test_99_move`, `test_100_copy`, `test_100_move`, `test_101_copy`, `test_101_move`. Types/data structures: `struct Struct99`, `struct Struct100`, `struct Struct101`. Constants/statics: `_`. Crate attributes/features: `crate_type = "lib"`. The file carries 31 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NOT`, `CHECK-DAG`; notable checked labels/symbols `call`, `size_limit`, `compiler_move`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `clone`, `test_99_copy`, `test_99_move`, `test_100_copy`, `test_100_move`, `test_101_copy`, `test_101_move`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `clone`, `test_99_copy`, `test_99_move`, `test_100_copy`, `test_100_move`, `test_101_copy` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Z annotate-moves=100 -Copt-level=0 -g`. The file carries 31 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NOT`, `CHECK-DAG`; notable checked labels/symbols `call`, `size_limit`, `compiler_move`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
