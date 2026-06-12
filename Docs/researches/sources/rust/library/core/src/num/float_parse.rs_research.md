# Research: sources/rust/library/core/src/num/float_parse.rs

## Purpose

This file provides the user-facing `FromStr` implementations for primitive floating-point parsing in `core`. It documents accepted decimal syntax, delegates actual conversion to the internal decimal-to-float implementation, and defines the stable `ParseFloatError` type used by `f32` and `f64` parsing.

## Important APIs/Data Structures

- `from_str_float_impl!($t)` is a macro that implements `FromStr` for a float type by returning `dec2flt::dec2flt(src)`.
- The macro is instantiated for `f32` and `f64`, and for `f16` only when `target_has_reliable_f16` is set.
- A fallback unstable `FromStr for f16` exists under `not(target_has_reliable_f16)` and currently calls `unimplemented!("requires target_has_reliable_f16")`.
- `ParseFloatError` is a stable, cloneable, comparable error wrapper with a private `kind: FloatErrorKind`.
- `FloatErrorKind` has two internal variants: `Empty` and `Invalid`.
- `impl Error for ParseFloatError` and `impl fmt::Display` expose stable error behavior and messages.

## Control Flow

For supported types, `from_str` is marked `#[inline(never)]` and simply calls `dec2flt::dec2flt(src)`. The inline decision is intentional: `dec2flt` is generic and aggressively inlineable, so preventing this public wrapper from inlining reduces repeated code generation while preserving at most the few relevant monomorphizations. Error formatting matches on `FloatErrorKind` and returns either "cannot parse float from empty string" or "invalid float literal".

## Dependencies

- Uses `crate::str::FromStr` for the trait implementation.
- Uses `crate::num::imp::dec2flt` for actual parsing and rounding.
- Uses `crate::error::Error` and `crate::fmt` for the stable error type.
- Depends on target cfg `target_has_reliable_f16` and unstable `f16` feature handling.

## Integration Points

This is the bridge between public string parsing, e.g. `"1.0".parse::<f32>()`, and the internal parser pipeline. The documented grammar accepts optional signs, decimal forms with optional exponent, and case-insensitive `inf`, `infinity`, and `nan`, while rejecting leading/trailing whitespace. `dec2flt` must construct `ParseFloatError` using the internal `FloatErrorKind`, and `f32.rs`/`f64.rs` supply the primitive constants and bit semantics that parsed values must satisfy.

## Risks

- The user-facing grammar and error behavior are stable; parser changes in `dec2flt` must not drift from this documentation.
- The non-reliable `f16` fallback panics via `unimplemented!`, so any accidental use on unsupported targets is a runtime failure rather than a parse error.
- The `#[inline(never)]` choice is a code-size/performance tradeoff; changing it may bloat code generation because the parser is generic and inline-heavy.
- `ParseFloatError` exposes only Display messages, not public error variants, so internal variant changes must preserve stable observable behavior.

## Test/Build Signals

Doctests in the macro documentation describe accepted examples and grammar. Build/test signals should include `FromStr` tests for `f32` and `f64`, cfg-gated `f16` parse tests on reliable targets, unsupported-target behavior for `f16`, exact error messages for empty and invalid input, and regression tests for whitespace rejection, special values, exponent syntax, and closest-representable rounding delegated to `dec2flt`.
