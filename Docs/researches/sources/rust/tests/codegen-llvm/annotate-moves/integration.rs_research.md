# Research: sources/rust/tests/codegen-llvm/annotate-moves/integration.rs

## Purpose

`sources/rust/tests/codegen-llvm/annotate-moves/integration.rs` is a LLVM IR codegen compiletest fixture. Test with large array (non-struct type, Copy) Test with Copy implementation Test with hand-implemented Clone (non-Copy) Arrays are initialized with a loop Arrays are initialized with a loop Tuple of scalars (even if large) may use scalar-pair repr, so may not be annotated Copied with explicit stores Initialized with loop Derived Clone on Copy type - the copy happens inside the generated clone impl It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `clone`, `test_pure_assignment_move`, `test_pure_assignment_copy`, `test_init_struct`, `test_tuple_of_scalars`, `test_tuple_of_structs`, `test_tuple_mixed`, `test_explicit_copy_assignment`, `test_array_move`, `test_array_in_struct_field`, `test_clone_noncopy`, `test_clone_explicit_copy`, `test_copy_ref`. Types/data structures: `struct NonCopyU64`, `struct ExplicitCopy`, `struct NonCopyStruct`, `struct InitializeStruct`, `type LargeArray`. Crate attributes/features: `crate_type = "lib"`. The file carries 63 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NOT`, `CHECK-DAG`; notable checked labels/symbols `call`, `integration`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `clone`, `test_pure_assignment_move`, `test_pure_assignment_copy`, `test_init_struct`, `test_tuple_of_scalars`, `test_tuple_of_structs`, `test_tuple_mixed`, `test_explicit_copy_assignment`, `test_array_move`, `test_array_in_struct_field`, `test_clone_noncopy`, `test_clone_explicit_copy`, `test_copy_ref`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `clone`, `test_pure_assignment_move`, `test_pure_assignment_copy`, `test_init_struct`, `test_tuple_of_scalars`, `test_tuple_of_structs` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Z annotate-moves=1 -Copt-level=0 -g`. The file carries 63 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NOT`, `CHECK-DAG`; notable checked labels/symbols `call`, `integration`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
