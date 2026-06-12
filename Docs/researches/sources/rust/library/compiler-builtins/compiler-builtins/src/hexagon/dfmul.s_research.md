# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/dfmul.s

## Purpose
Implements Hexagon double-precision multiplication builtin `__hexagon_muldf3`, with QDSP and fast-math aliases. It supplies the target-specific compiler runtime symbol for `f64` multiplication.

## Important APIs/Data Structures
Operands and results are held in paired registers. The routine uses `dfclass` to identify normal, zero, infinity, denormal, and NaN classes; integer multiply instructions to build the significand product; `convert_d2df` for final conversion; and `USR` updates for floating status flags.

## Control Flow
The normal path extracts exponents/signs, forms normalized significands, multiplies them, normalizes and rounds the product, and returns. Overflow/underflow paths are separated into `.Lmul_ovf_unf`, `.Lpossible_unf1`, `.Lmul_ovf`, and `.Lmul_tiny`. `.Lmul_abnormal` handles denormal normalization and special values, including invalid zero-times-infinity and NaN propagation.

## Dependencies
Depends on Hexagon double classification, integer multiword arithmetic, conversion instructions, and assembler directives for aliases and symbol sizes.

## Integration Points
Used by Hexagon compiler-builtins for `__muldf3`-style lowering and by `dffma.s` for one abnormal fallback path. Aliases support `__qdsp_muldf3`, `__hexagon_fast_muldf3`, and `__hexagon_fast2_muldf3`.

## Risks
High-risk areas are denormal scaling, sticky-bit rounding, zero/infinity invalid exceptions, sign construction, and `USR` exception flag updates. Alias or size directive mistakes can affect linkers and debuggers.

## Test/Build Signals
The Hexagon assembler should accept packet syntax and emit all aliases. Numeric tests should cover sign combinations, subnormal operands/results, overflow, underflow, exact products, inexact rounding, NaN, infinity, and `0 * inf`.
