# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/trailing_zeros.rs

## Purpose
Implements trailing-zero count compiler builtins for 32-, 64-, and 128-bit integers.

## Important APIs/Data Structures
Public intrinsics include `__ctzsi2`, `__ctzdi2`, and `__ctzti2`, with optimized-C shim support. The implementation uses primitive `trailing_zeros()` or splits 128-bit values as needed.

## Control Flow
For each width the function returns the number of low-order zero bits. Wider handling checks the lower half first and adds the half width when the low half is zero.

## Dependencies
Depends on `intrinsics!`, support traits if used by the implementation, and primitive integer operations.

## Integration Points
Satisfies compiler-rt/libgcc `ctz` libcalls emitted by LLVM. May be used by other integer algorithms needing bit scans.

## Risks
ABI preconditions may state nonzero input for some `ctz` symbols, while primitive behavior on zero returns the bit width. Optimized-C replacement cfg must preserve symbol behavior.

## Test/Build Signals
Tests should cover zero, one, powers of two, all ones, high bit only, and 128-bit values with zero low half.
