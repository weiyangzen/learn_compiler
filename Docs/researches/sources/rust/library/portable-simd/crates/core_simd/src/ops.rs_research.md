# Research: sources/rust/library/portable-simd/crates/core_simd/src/ops.rs

## Purpose
This file implements indexing and core arithmetic, bitwise, division/remainder, and shift operators for `Simd<T, N>`.

## Important APIs/Data Structures
It implements `Index` and `IndexMut` by delegating to array views. Macros `unsafe_base`, `wrap_bitshift`, `int_divrem_guard`, `for_base_types`, and `for_base_ops` generate operator implementations over supported scalar types. Submodules add assignment operators, borrowed-reference operator support, scalar RHS shifts, and unary operators.

## Control Flow
Index operations access `as_array` or `as_mut_array`. Basic arithmetic and bitwise operations call SIMD intrinsics. Integer division and remainder first panic if any divisor lane is zero, guard the signed `MIN / -1` or `MIN % -1` overflow case, and use scalar fallback loops on aarch64. Shifts mask RHS lane values by bit width minus one to avoid LLVM poison for overshifts.

## Dependencies
It depends on `Simd`, `SimdElement`, `Select`, `SimdPartialEq`, core operator traits, SIMD intrinsics, and submodules under `ops/`.

## Integration Points
These implementations are foundational for examples, numeric traits, reductions, masks, pointer offset calculations, and user arithmetic. The division/remainder behavior bridges LLVM SIMD intrinsic rules with Rust scalar semantics.

## Risks
Unsafe intrinsic calls require correct vector types. Integer division guards must match Rust semantics and avoid LLVM undefined behavior. Shift wrapping behavior is intentionally chosen and must remain consistent with scalar MIR expectations.

## Test/Build Signals
Arithmetic, bitwise, shift, division-by-zero panic, signed overflow, aarch64-specific tests, Clippy, Miri, and cross-target CI are key validation signals.
