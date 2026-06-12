# Research: sources/rust/library/compiler-builtins/libm/src/math/trunc.rs

## Purpose
This file implements truncation toward zero for enabled float widths and tests the generic status-producing truncation routine.

## Important APIs/Data Structures
Public APIs are `truncf16`, `truncf`, `trunc`, and `truncf128` under their respective cfgs. Each returns only the `.val` from `generic::trunc_status`. Tests use `Float`, `FpResult`, `Hex`, and `Status`.

## Control Flow
`truncf` and `trunc` first invoke `select_implementation!` to use a wasm32 intrinsic arch implementation when configured, then fall back to `generic::trunc_status`. The f16/f128 variants directly call the generic path. Tests define reusable cases for exact values, infinities, signed zero, and inexact fractional values.

## Dependencies
It depends on sibling `generic` routines, the `select_implementation!` macro, and support test utilities/macros. Conditional builds depend on `f16_enabled`, `f128_enabled`, wasm32, and `intrinsics_enabled`.

## Integration Points
These wrappers expose truncation APIs while preserving a shared status-aware generic implementation for testing. Architecture-specific overrides can replace only the public-value path.

## Risks
Architecture overrides must match generic bit behavior, especially signed zero and inexact fractional truncation. The public functions discard status flags, so status correctness is only observable through tests of `generic::trunc_status`.

## Test/Build Signals
Local tests check each enabled width, including powers where all fractional bits are absent (`2^23`, `2^52`, etc.) and signed-zero results.
