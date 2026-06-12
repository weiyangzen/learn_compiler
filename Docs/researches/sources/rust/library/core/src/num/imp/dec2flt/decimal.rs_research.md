# Research: sources/rust/library/core/src/num/imp/dec2flt/decimal.rs

## Purpose

`decimal.rs` defines the compact decimal representation used immediately after parsing a finite floating-point string. It stores a sign, a 64-bit mantissa, a decimal exponent, and a `many_digits` flag, then provides the native float fast path for cases that can be rounded exactly without the heavier Eisel-Lemire or long-mantissa algorithms.

## Important APIs and Data Structures

- `Decimal { exponent, mantissa, negative, many_digits }` is the parsed `mantissa * 10^exponent` form.
- `try_fast_path<F: Lemire>() -> Option<F>` attempts direct `f32`, `f64`, or supported `f16` construction.
- `can_use_fast_path<F: Lemire>()` checks exponent range, mantissa range, and digit truncation status.
- `INT_POW10` supports disguised fast-path conversion by moving some power of ten from the exponent into the mantissa.

## Control Flow

`try_fast_path` first installs the architecture-specific FPU precision guard from `fpu::set_precision`, then rejects inputs outside the fast-path envelope. Normal fast-path cases convert the mantissa with `F::from_u64` and multiply or divide by a cached small power of ten. Disguised fast-path cases multiply the mantissa by a small power of ten, recheck the mantissa bound, then multiply by the largest direct fast-path power.

## Dependencies

The file depends on the local `dec2flt::Lemire` trait for format-specific constants and conversion hooks, and on `dec2flt::fpu::set_precision` for x87 precision control on affected x86 targets. It uses no allocation and relies only on small fixed tables.

## Integration Points

`parse.rs` constructs `Decimal` values, and `dec2flt::dec2flt` calls `try_fast_path` before invoking Eisel-Lemire. The fast path must agree with the later conversion stages because a successful return bypasses all fallback rounding logic.

## Risks

The key risk is incorrect rounding caused by intermediate precision, mantissa overflow in disguised cases, or accepting values with truncated significant digits. The `many_digits` check is therefore part of correctness, not just performance. `INT_POW10` indexing also relies on the `Lemire` exponent bounds keeping disguised shifts within the table.

## Test and Build Signals

Useful signals are float parsing tests for small mantissas and exponents, disguised fast-path boundary cases, negative zero/sign handling through the caller, and x86 builds without SSE2. Size-optimized builds may skip this fast path from `mod.rs`, so both optimized and non-optimized configurations matter.
