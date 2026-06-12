# Research: sources/rust/tests/codegen-llvm/annotate-moves/call-arg-scope.rs

## Purpose

`sources/rust/tests/codegen-llvm/annotate-moves/call-arg-scope.rs` is a LLVM IR codegen compiletest fixture. This test verifies that function call and return instructions use the correct debug scopes when passing/returning large values. The actual move/copy operations may be annotated, but the CALL and RETURN instructions themselves should reference the source location, NOT have an inlinedAt scope pointing to compiler_move/compiler_copy. Test 1: Single argument call Test 2: Multiple arguments of different types Test 3: Return value Test 4: Calling a function that returns a large value Test 5: Mixed scenario - passing and. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `test_call_with_single_arg`, `helper_single`, `test_call_with_multiple_args`, `helper_multiple`, `test_return_large_value`, `test_call_returning_large`, `make_large_struct`, `test_mixed_call`, `transform_large`. Types/data structures: `struct LargeStruct`, `struct MediumStruct`, `struct SmallStruct`. Crate attributes/features: `crate_type = "lib"`. The file carries 29 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-DAG`; notable checked labels/symbols `call_arg_scope`, `call`, `ret`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `test_call_with_single_arg`, `helper_single`, `test_call_with_multiple_args`, `helper_multiple`, `test_return_large_value`, `test_call_returning_large`, `make_large_struct`, `test_mixed_call`, `transform_large`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `test_call_with_single_arg`, `helper_single`, `test_call_with_multiple_args`, `helper_multiple`, `test_return_large_value`, `test_call_returning_large` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Z annotate-moves=8 -Copt-level=0 -g`. The file carries 29 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-DAG`; notable checked labels/symbols `call_arg_scope`, `call`, `ret`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
