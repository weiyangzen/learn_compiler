# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/sdiv.rs

## Purpose
Implements signed division, remainder, and combined division/remainder builtins using the unsigned division helpers.

## Important APIs/Data Structures
Macros `sdivmod!`, `sdiv!`, and `smod!` generate signed wrappers around unsigned functions. Public symbols include `__divmodsi4`, `__divsi3`, `__modsi3`, `__divmoddi4`, `__divdi3`, `__moddi3`, `__divmodti4`, `__divti3`, and `__modti3`, with AVR-specific ABI handling for 32-bit combined division.

## Control Flow
Each wrapper records operand signs, converts operands to unsigned magnitudes with wrapping negation, calls the matching unsigned division or divmod routine, then conditionally negates quotient and remainder according to C/Rust signed division rules.

## Dependencies
Depends on `crate::int::udiv::*`, the `intrinsics!` macro, and ABI attributes such as `arm_aeabi_alias` and `maybe_use_optimized_c_shim`.

## Integration Points
These symbols satisfy LLVM/libgcc signed integer division libcalls. They bridge generic signed behavior to the specialized unsigned division algorithms in `specialized_div_rem`.

## Risks
The `MIN / -1` overflow case relies on wrapping arithmetic. Remainder sign must follow the dividend. AVR combined-return ABI differs from non-AVR and is easy to regress.

## Test/Build Signals
Tests should cover sign combinations, min/max operands, exact and inexact division, remainder sign, divide-by-zero runtime behavior, 32/64/128-bit widths, and AVR vs non-AVR signatures.
