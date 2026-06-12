# Research: sources/rust/library/core/src/fmt/nofloat.rs

## Purpose

This file is the replacement float-formatting module used when `no_fp_fmt_parse` is enabled. It intentionally disables normal floating-point formatting by providing `Debug` implementations that panic.

## Important APIs and Data Structures

- Imports `Debug`, `Formatter`, and `Result` from `crate::fmt`.
- Defines a `floating!` macro that implements `Debug` for each listed float primitive.
- Applies the macro to `f16`, `f32`, `f64`, and `f128`.

## Control Flow

Every generated `Debug::fmt` implementation ignores the formatter and immediately panics with `"floating point fmt support is turned off"`. No `Display`, `LowerExp`, or `UpperExp` implementations are provided here.

## Dependencies

The file depends only on `crate::fmt::{Debug, Formatter, Result}` and the `no_fp_fmt_parse` module selection in `fmt/mod.rs`.

## Integration Points

`fmt/mod.rs` includes this file instead of `float.rs` under `#[cfg(no_fp_fmt_parse)]`. This gives targets or builds without float formatting parser support a deliberate fail-fast behavior for float `Debug`.

## Risks

Any code that attempts to debug-format floats under this configuration will panic. Because only `Debug` is implemented here, trait availability differs from the full float formatting path. This file must stay aligned with the set of primitive float types expected by `fmt/mod.rs`.

## Test and Build Signals

Build signals are cfg-specific: a `no_fp_fmt_parse` build should compile these impls and exclude `float.rs`. Tests for this configuration should assert that float debug formatting panics with the expected message and that non-float formatting continues to work through `fmt/mod.rs`.
