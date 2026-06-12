# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/addsub.rs

## Purpose
Implements Rust-specific 128-bit addition and subtraction intrinsics, including overflow-reporting variants for signed and unsigned `i128`/`u128`.

## Important APIs/Data Structures
Traits `UAddSub`, `AddSub`, `Addo`, and `Subo` layer unsigned double-word carry handling over `crate::support::{DInt, Int, MinInt}`. Public symbols include `__rust_i128_add`, `__rust_i128_addo`, `__rust_u128_add`, `__rust_u128_addo`, `__rust_i128_sub`, `__rust_i128_subo`, `__rust_u128_sub`, and `__rust_u128_subo`.

## Control Flow
Unsigned addition adds low halves with carry and high halves with propagated carry. Subtraction negates the subtrahend via two's complement and adds. Overflow variants compute the result, compare signs/order, store an `i32` overflow flag, and return the wrapped result.

## Dependencies
Depends on support traits for splitting and reconstructing wide integers, plus the `intrinsics!` macro for symbol/linkage handling.

## Integration Points
These `__rust_*` symbols are Rust compiler support functions for 128-bit arithmetic and overflow checking.

## Risks
Carry propagation across halves and signed overflow predicates are the key correctness points. The overflow flag pointer must be valid and written exactly once.

## Test/Build Signals
Tests should cover carry from low to high, wraparound, signed positive/negative overflow, subtraction borrow, zero cases, and both `i128` and `u128` variants.
