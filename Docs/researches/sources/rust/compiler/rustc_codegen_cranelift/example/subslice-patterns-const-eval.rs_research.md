# Research: sources/rust/compiler/rustc_codegen_cranelift/example/subslice-patterns-const-eval.rs

## Purpose

This run-pass example compares compile-time and runtime evaluation of array subslice patterns.

## Important APIs/Data Structures

Important data/APIs are structs `N` and `Z`, macros `n!`, `z!`, `zed!`, `compare_evaluation!`, and `repeat!`, plus pattern forms using `x @ ..`, `ref x @ ..`, and borrowed arrays.

## Control Flow

`main` macro-expands many cases for non-zero-sized and zero-sized element types, evaluates each expression as a const, through a const fn/static, and at runtime, then asserts all results match.

## Dependencies

Dependencies are const evaluation, pattern matching on arrays/slices, macro expansion, `PartialEq`/`Debug` derives, and the standard library.

## Integration Points

It is part of `BASE_SYSROOT_SUITE` as `aot.subslice-patterns-const-eval`, checking that cg_clif handles code generated from const-evaluated pattern forms.

## Risks

Risks include const-eval/codegen mismatches, zero-sized type layout edge cases, borrow promotion behavior, and macro-generated diagnostics being harder to debug.

## Test/Build Signals

Signals are successful AOT compile/run and equality assertions for all const/runtime comparisons.
