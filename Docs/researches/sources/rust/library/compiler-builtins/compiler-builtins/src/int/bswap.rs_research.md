# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/bswap.rs

## Purpose
Defines byte-swap compiler builtins for 32-, 64-, and 128-bit integers.

## Important APIs/Data Structures
Public intrinsics are `__bswapsi2(u32) -> u32`, `__bswapdi2(u64) -> u64`, and `__bswapti2(u128) -> u128`. Each uses the primitive `swap_bytes()` method.

## Control Flow
There is no branching; each function returns the byte-reversed input. The `maybe_use_optimized_c_shim` attribute lets the macro delegate to an optimized C implementation when configured.

## Dependencies
Depends on `intrinsics!` macro expansion and primitive integer methods.

## Integration Points
Used by LLVM/libgcc-compatible lowering for byte-order reversal operations. Optimized C shims can replace these Rust bodies for targets with tuned assembly.

## Risks
Low algorithmic risk; integration risk is mostly symbol/linkage selection and 128-bit availability on constrained targets.

## Test/Build Signals
Tests should verify known byte patterns, zero/all-ones identity behavior, and that optimized-C cfg still links the correct symbol names.
