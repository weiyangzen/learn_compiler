# Research: sources/rust/library/core/src/num/error.rs

## Purpose

`error.rs` defines error types used by integer conversion and parsing APIs in `core::num`. It provides `TryFromIntError` for checked integral conversions, `ParseIntError` for string-to-integer parsing, and the shared `IntErrorKind` enum used to classify parse and conversion failures.

## Important APIs and Data Structures

- `TryFromIntError(pub(crate) IntErrorKind)` is a copyable error returned by failing checked integer conversions.
- `TryFromIntError::kind` is an unstable accessor exposing the underlying `IntErrorKind`.
- `ParseIntError { pub(super) kind: IntErrorKind }` is the stable parse error returned by primitive integer parsing APIs.
- `ParseIntError::kind` is a stable const accessor for the detailed failure kind.
- `IntErrorKind` is a non-exhaustive enum with `Empty`, `InvalidDigit`, `PosOverflow`, `NegOverflow`, `Zero`, and unstable `NotAPowerOfTwo`.
- `Display` impls provide stable human-readable messages for both error types.
- `Error` impls integrate the types with the core error trait.
- Const `From<Infallible>` and unstable const `From<!>` impls support conversion from impossible errors.

## Control Flow

There is no complex runtime control flow. Error values are small wrappers around `IntErrorKind`. Display for `TryFromIntError` always emits a single out-of-range conversion message. Display for `ParseIntError` matches on `kind` and maps each variant to a fixed message. The `From<Infallible>` and `From<!>` impls use empty matches, preserving exhaustiveness and future compatibility if `Infallible` becomes an alias of the never type.

## Dependencies

This file depends on `crate::convert::Infallible`, `crate::error::Error`, and `crate::fmt`. It is part of the numeric module infrastructure used by primitive integer parsing and checked conversion implementations elsewhere in `core`.

## Integration Points

Primitive integer `from_str_radix` and `FromStr` impls return `ParseIntError`. Checked conversions that can fail return `TryFromIntError`. Non-zero integer constructors and alignment-related conversions can use `IntErrorKind::Zero` or `NotAPowerOfTwo` to explain failures. The stable `kind` accessor on `ParseIntError` is intended for user matching, so adding variants is possible only because the enum is non-exhaustive.

## Risks

Display strings are user-visible and may be relied on by tests, even though matching should use `kind`. Adding or stabilizing `IntErrorKind` variants affects pattern-matching guidance and documentation. The unstable `TryFromIntError::kind` exposes more detail than the stable display message and must remain consistent with construction sites. The `From<!>` impl is tied to never-type stabilization and must preserve compatibility with the `Infallible` conversion.

## Test and Build Signals

Build signals include successful compilation with feature gates for `try_from_int_error_kind`, `never_type`, and const conversion attributes. Behavioral tests should cover all `ParseIntError` display messages, `kind` access for parse failures, `TryFromIntError` display, impossible conversions from `Infallible` / `!` type-checking, and construction sites producing `Empty`, `InvalidDigit`, positive overflow, negative overflow, zero, and not-a-power-of-two failures.
