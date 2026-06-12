# Research: sources/rust/library/compiler-builtins/libm/src/math/support/big/tests.rs

## Purpose
This file is the focused test suite for the custom 256-bit integer support used by `libm` helpers. It validates widening, signed/unsigned reinterpretation, bitwise not, wide multiplication, shifts, ordering, and narrowing division for `u256` and `i256`.

## Important APIs/Data Structures
The tests exercise `u256`, `i256`, `DInt`, `HInt`, `MinInt`, `Int`, and `NarrowingDiv`. `LOHI_SPLIT` provides a mixed high/low pattern that catches cross-limb mistakes. Most expected values are constructed with explicit `lo` and `hi` fields or via `from_lo_hi`, `widen`, `widen_hi`, and `zero_widen`.

## Control Flow
The file is a collection of independent `#[test]` functions. Shift tests combine exhaustive-style loops over representative low/high values with table-driven edge cases around limb boundaries. Division tests iterate rotated `i8` patterns cast to `u128`, multiply them wide, and verify quotient/remainder recovery.

## Dependencies
It depends on the parent `big` module for the wide integer types and on `crate::support` integer traits. It uses `std::eprintln` only for richer test failure diagnostics.

## Integration Points
These tests protect arithmetic assumptions used by support code such as `NarrowingDiv` and modular reduction. The behavior of debug versus release overflow shifts is intentionally encoded.

## Risks
The test coverage is broad but still pattern-based; it cannot prove all 256-bit arithmetic cases. Changes to shift overflow semantics, signed right shifts, or field layout will break assumptions quickly.

## Test/Build Signals
Run with the `libm` test suite. Debug builds should expect `shr_u256_overflow` to panic; non-debug builds expect wrapped shift amounts.
