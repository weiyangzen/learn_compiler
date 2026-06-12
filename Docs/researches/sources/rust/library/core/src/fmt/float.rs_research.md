# Research: sources/rust/library/core/src/fmt/float.rs

## Purpose

This file implements floating-point formatting for targets with floating-point formatting support enabled. It provides `Debug`, `Display`, `LowerExp`, and `UpperExp` implementations for supported float primitives by delegating decimal conversion to `flt2dec` and padding to `Formatter`.

## Important APIs and Data Structures

- `GeneralFormat` decides whether default debug formatting should use exponential notation based on magnitude after rounding assumptions.
- `impl_general_format!` implements that decision for `f32`, `f64`, and conditionally `f16`.
- `float_to_decimal_common_exact` and `float_to_decimal_common_shortest` format fixed decimal output with exact precision or shortest representation.
- `float_to_exponential_common_exact` and `float_to_exponential_common_shortest` format scientific notation with exact or shortest representation.
- `float_to_decimal_display`, `float_to_exponential_common`, and `float_to_general_debug` select the correct helper based on formatter flags and precision.
- The `floating!` macro implements the public formatting traits for `f32`, `f64`, and conditionally reliable `f16`.
- Fallback impls for unreliable `f16` and `f128` debug output print raw bits in hexadecimal.

## Control Flow

`Display` calls `float_to_decimal_display`, which chooses `Sign::Minus` or `Sign::MinusPlus` from `Formatter::sign_plus()` and then chooses exact formatting if precision is present or shortest formatting otherwise. `LowerExp` and `UpperExp` share `float_to_exponential_common`, differing only in exponent letter case. `Debug` uses `float_to_general_debug`: explicit precision preserves legacy decimal behavior, while no precision chooses exponential notation for very small nonzero or very large magnitudes and otherwise uses decimal shortest formatting with at least one fractional digit.

The conversion helpers allocate stack buffers of `MaybeUninit<u8>` and `MaybeUninit<numfmt::Part>`, call `flt2dec` strategy functions, then pass the resulting ASCII-only formatted parts to `Formatter::pad_formatted_parts`.

## Dependencies

The file depends on `crate::fmt::{Debug, Display, Formatter, LowerExp, Result, UpperExp}`, `crate::mem::MaybeUninit`, and `crate::num::imp::{flt2dec, fmt as numfmt}`. It also depends on `Formatter` private options and padding helpers from `fmt/mod.rs`.

## Integration Points

`fmt/mod.rs` includes this module when `not(no_fp_fmt_parse)`. The implementations attach directly to primitive float types, so the format macros route `{}`, `{:?}`, `{:e}`, and `{:E}` through this file. Integer-like padding and sign handling are shared with the general formatter through `numfmt::Formatted` and `Formatter::pad_formatted_parts`.

## Risks

Floating output has high compatibility sensitivity. Changes can alter user-visible formatting, precision behavior, exponent selection, padding, or signs. The stack buffer sizes must remain sufficient for supported float conversions. The unsafe call to `pad_formatted_parts` depends on `flt2dec` producing only valid ASCII/UTF-8 parts. `f16` support is target-dependent, and unreliable targets deliberately fall back to hex bits to avoid backend failures.

## Test and Build Signals

Useful signals include core formatting tests for fixed, shortest, debug, exponential, precision, width, sign, zero padding, NaN, infinities, negative zero, and target-specific `f16`. The `no_fp_fmt_parse` cfg selects `nofloat.rs` instead, so build matrices should cover both configurations.
