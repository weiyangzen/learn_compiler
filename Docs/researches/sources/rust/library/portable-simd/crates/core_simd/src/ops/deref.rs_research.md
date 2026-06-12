# Research: sources/rust/library/portable-simd/crates/core_simd/src/ops/deref.rs

## Purpose
This submodule implements arithmetic and bitwise operators for borrowed SIMD vectors so expressions can combine `Simd<T, N>` and `&Simd<T, N>` operands.

## Important APIs/Data Structures
Macros `deref_lhs`, `deref_rhs`, and `deref_ops` generate implementations for `Add`, `Mul`, `Sub`, `Div`, `Rem`, `BitAnd`, `BitOr`, `BitXor`, `Shl`, and `Shr` across borrowed LHS, borrowed RHS, and both-borrowed forms.

## Control Flow
Every generated method dereferences borrowed operands and delegates to the owned SIMD operator implementation.

## Dependencies
It depends on `super::*`, `Simd`, `SimdElement`, and the owned operator implementations from `ops.rs`.

## Integration Points
This improves ergonomics for iterator reductions and generic code that naturally handles references, including `iter.rs` borrowed `Sum` and `Product` implementations.

## Risks
The file duplicates operator coverage and must remain in sync with supported owned operators. It only works for operators whose owned implementation returns the same `Simd` type.

## Test/Build Signals
Borrowed arithmetic expressions and iterator reductions over `&Simd` values are the main signals.
