# Research: sources/rust/library/coretests/tests/num/ops.rs

## Purpose
This file verifies that primitive numeric and boolean types expose the expected `core::ops` trait implementations for owned and referenced operands.

## Important APIs/Data Structures
Macros `impl_defined!`, `impls_defined!`, `test_op!`, `test_arith_op!`, `test_bitop!`, `test_bitop_assign!`, `test_shift!`, and `test_shift_assign!` generate assertions for `Neg`, `Not`, arithmetic traits, bitwise traits, assignment traits, and shift traits.

## Control Flow
Macro expansion produces test functions. Each generated test constructs literal operands, calls trait methods directly, and compares the result with expected zero, false, or identity outcomes. Assignment variants mutate local `lhs` values and assert final state.

## Dependencies
It imports `core::ops::*` and relies on primitive integer, float, and bool operator impls, including mixed shift RHS integer types.

## Integration Points
The file is included by `num/mod.rs` and complements semantic arithmetic tests by checking implementation availability and reference-forwarding impls.

## Risks
Coverage is compile-time and simple-value heavy. It can catch missing impls or changed reference forwarding, but it does not deeply validate arithmetic semantics beyond trivial operands.

## Test/Build Signals
Compilation is a major signal: missing trait impls fail to type-check. Runtime assertions confirm direct trait calls for owned and borrowed operands yield expected values.
