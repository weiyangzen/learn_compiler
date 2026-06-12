# Research: sources/rust/library/core/src/fmt/num.rs

## Purpose

`num.rs` implements formatting for primitive integer numeric types in `core::fmt`. It covers binary, octal, hexadecimal, decimal display, debug forwarding, scientific notation for integers, and the unstable `format_into` API that writes into caller-owned `NumBuffer`s.

## Important APIs and Data Structures

- `radix_integer!` and `radix_integers!` implement `Binary`, `Octal`, `LowerHex`, and `UpperHex` for signed and unsigned integer pairs.
- `impl_Debug!` makes integer `Debug` delegate to lower/upper hex debug modes or decimal `Display`.
- `impl_Display!` implements decimal `Display`, hidden `_fmt` helpers, and unstable `format_into`.
- `impl_Exp!` implements integer `LowerExp` and `UpperExp`.
- `DECIMAL_PAIRS` is the two-digit lookup table used by the fast decimal paths.
- `slice_buffer_to_str` converts initialized ASCII bytes in a `MaybeUninit<u8>` buffer into `&str`.
- `u128::_fmt_inner`, `enc_16lsd`, and `div_rem_1e16` provide the specialized 128-bit decimal path.

## Control Flow

Non-decimal formatting repeatedly divides by the radix and writes digits from the end of a fixed buffer before calling `Formatter::pad_integral`. Decimal formatting similarly right-aligns digits, but uses the `DECIMAL_PAIRS` lookup table to emit four digits, then two, then one. Signed display converts through `unsigned_abs()` and passes the sign separately.

The `u128` path splits the number into 16-decimal chunks with `div_rem_1e16`, encodes lower chunks at fixed offsets, then formats the remaining high digits with the same pair table. Scientific notation computes exponent and coefficient precision, optionally rounds half to even, writes a coefficient plus `e`/`E` exponent, and pads either as one string or as formatted parts when extra zeros are needed.

## Dependencies

The file depends on `crate::fmt::{Formatter, NumBuffer}`, `crate::mem::MaybeUninit`, `crate::num::imp::fmt` formatted-part support, `crate::str`, integer methods such as `ilog10`, `checked_ilog10`, `unsigned_abs`, and target/config gates including `optimize_for_size`, pointer width, and `wasm32`.

## Integration Points

These impls are the public `core::fmt` formatting behavior for all primitive integers and are used by `format!`, `write!`, `to_string`, debug formatting, and compiler-generated formatting paths. Hidden `_fmt` methods are exposed only for formatting internals, and unstable `format_into` integrates with `fmt::NumBuffer`.

## Risks

Most logic relies on carefully proven buffer sizes, initialized ranges, and ASCII-only writes before `from_utf8_unchecked`. A bad offset or digit-count invariant can cause undefined behavior or incorrect formatting. `u128` division constants are performance-critical and correctness-critical. `optimize_for_size` uses separate fallback paths, so changes must preserve behavior in both configurations. Scientific rounding must keep exponent and coefficient in sync.

## Test and Build Signals

Signals include successful `core` builds across pointer widths and `optimize_for_size`, rustdoc examples for formatting and `format_into`, compiletest coverage for primitive formatting, and behavioral checks around zero, min/max signed values, prefixes, alternate formatting, precision, rounding, and `u128::MAX`.
