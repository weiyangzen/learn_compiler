# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/float/cmp.rs

## Purpose
This module implements soft-float comparison intrinsics and target-specific comparison result conventions.

## Important APIs/Data Structures
It defines target-dependent `CmpResult`, internal enum `Result`, helpers `cmp<F>` and `unord<F>`, and exported comparison symbols for f16/f32/f64/f128 plus ARM AEABI boolean wrappers.

## Control Flow
`cmp` detects NaNs as unordered, treats both signed zeros as equal, then compares signed bit representations, flipping ordering when both values are negative. Result mapping methods produce libgcc-compatible return values, with different unordered values for default versus greater/equal families. ARM wrappers test the integer result against zero to return `i32` booleans.

## Dependencies
It depends on `crate::support::{Float, MinInt, cfg_if}` and target cfgs for AArch64, arm64ec, wasm, AVR, ARM, and f128 support.

## Integration Points
The exported symbols are compiler runtime libcalls for floating comparisons. `builtins-test/tests/cmp.rs` checks NaN/unordered semantics and ARM wrappers.

## Risks
Return type width and unordered mapping vary by target and must match LLVM, compiler-rt, GCC, and libgcc. Sign-bit integer comparisons assume two's/ones-complement style integer ordering as noted in comments.

## Test/Build Signals
Comparison tests fuzz all enabled float types. Symbol-check helps ensure target-specific exports do not conflict.
