# Research: sources/rust/library/core/src/num/imp/flt2dec/mod.rs

## Purpose

`flt2dec/mod.rs` coordinates binary-float-to-decimal formatting. It documents shortest, exact, and fixed modes, re-exports decoding, declares Dragon and Grisu strategies, and converts generated digit buffers into reusable formatted string parts.

## Important APIs and Data Structures

- `MAX_SIG_DIGITS` is the shortest-mode buffer requirement.
- `round_up(&mut [u8]) -> Option<u8>` increments decimal digit buffers with carry.
- `Sign` controls minus-only versus explicit plus formatting.
- `to_shortest_str`, `to_shortest_exp_str`, `to_exact_exp_str`, and `to_exact_fixed_str` format decoded digits into `Formatted`.
- `digits_to_dec_str` and `digits_to_exp_str` build `Part` slices.

## Control Flow

High-level formatting functions decode the float, determine the sign, special-case NaN/infinity/zero, then call a supplied digit-generation closure for finite numbers. Decimal or exponential output is selected by mode and exponent bounds. Exact/fixed paths estimate buffer needs, apply requested precision or last-digit limits, and represent excessive trailing zeros as `Part::Zero` rather than materializing every digit.

## Dependencies

The module depends on `decoder`, `estimator`, `strategy::{dragon, grisu}`, shared `fmt::{Formatted, Part}`, and `MaybeUninit` for caller-provided scratch buffers.

## Integration Points

Primitive float formatting in core/std can pass `strategy::grisu::format_shortest` or `format_exact` closures into these APIs. The returned `Formatted` object is assembled by higher layers through `fmt.rs` part writing.

## Risks

The APIs rely on sufficient buffer and part-array sizes enforced by assertions. Lifetime handling around initialized `MaybeUninit` slices must stay correct. Exact/fixed formatting must avoid double rounding when the requested precision truncates generated digits.

## Test and Build Signals

Signals include coretests for `num::flt2dec`, formatting of special values and signed zeros, shortest/exponential threshold behavior, very large precision requests, trailing zero padding, uppercase exponent prefixes, and small output buffers that should assert or be rejected by callers.
