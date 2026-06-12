# Research: sources/rust/library/compiler-builtins/libm/src/math/support/hex_float.rs

## Purpose
This file parses C-style hexadecimal float literals at compile time and formats floats/integers as stable hex diagnostics. It supports exact literal construction for `hf32`, `hf64`, and conditionally `hf16`/`hf128`.

## Important APIs/Data Structures
Public constructors `hf16`, `hf32`, `hf64`, and `hf128` call `parse_hex_exact`. `parse_any` returns bit patterns plus `Status` for a requested `Round`. `HexFloatParseError` carries static parse errors. `Parsed` stores finite values as `sig * 2^exp`. The nested `hex_fmt` module provides `DisplayHex` and `Hex<T>`.

## Control Flow
Parsing handles sign, `inf`, `nan`, or `0x...p...` finite forms. `parse_hex` accumulates up to a 128-bit significand and tracks inexact dropped digits. `parse_finite` computes target exponent limits, rounds via `shr_odd_rounding` and `shr2_round`, then flags inexact, underflow, or overflow. Formatting chooses NaN, infinity, zero, normal, or subnormal output paths.

## Dependencies
It depends on `Round`, `Status`, `f32_from_bits`, `f64_from_bits`, `Float`, and `div_ceil_u32`. Conditional code uses enabled `f16`/`f128`.

## Integration Points
The `hf*` macros in `macros.rs` wrap these const constructors. Tests and math constants use them for exact bit-level expectations and diagnostics.

## Risks
The supported target float shape is bounded by `bits <= 128` and `sig_bits <= 119`. Extremely long strings saturate exponent arithmetic and intentionally mark significand inexactness. Exact constructors panic on any non-OK status.

## Test/Build Signals
Large test modules cover parsing, panicking precision/overflow/underflow cases, rounding modes, macro expansion, and `Hex` display for all enabled float widths.
