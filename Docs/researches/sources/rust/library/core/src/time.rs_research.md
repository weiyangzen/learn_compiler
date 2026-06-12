# Research: sources/rust/library/core/src/time.rs

## Purpose

This file defines `core::time::Duration`, a platform-independent span of non-negative time represented as whole seconds plus a normalized nanosecond fraction. It provides construction, inspection, arithmetic, formatting, summation, and floating-point conversion behavior for `Duration`.

## Important APIs and Data Structures

- `Duration { secs: u64, nanos: Nanoseconds }` is the central type; `nanos` is always less than one billion.
- Constants include `ZERO`, `MAX`, and unstable unit constants such as `SECOND`, `MILLISECOND`, `MICROSECOND`, and `NANOSECOND`.
- Constructors include `new`, `from_secs`, `from_millis`, `from_micros`, `from_nanos`, `from_nanos_u128`, `from_hours`, `from_mins`, and unstable week/day constructors.
- Inspection APIs include `as_secs`, `subsec_millis`, `subsec_micros`, `subsec_nanos`, `as_millis`, `as_micros`, `as_nanos`, `as_secs_f32`, `as_secs_f64`, and unstable millisecond float accessors.
- Arithmetic comes in checked, saturating, panicking operator, and assignment forms.
- `TryFromFloatSecsError` records negative versus overflow-or-NaN conversion failures.

## Control Flow

Constructors normalize input units into seconds plus subsecond nanoseconds. `Duration::new` carries nanoseconds into seconds and panics on seconds overflow. Integer unit constructors split inputs by unit-per-second constants and use `Nanoseconds::new_unchecked` only after proving the subsecond value is in range.

Checked arithmetic computes with explicit carry and borrow across the seconds/nanoseconds boundary. Saturating operations wrap checked operations and choose `Duration::MAX` or `Duration::ZERO` on failure. Operator implementations call checked operations and panic with operation-specific messages on overflow or division by zero. `Sum` accumulates seconds and nanoseconds separately, periodically folding nanoseconds into seconds to avoid overflow.

Floating-point construction uses the `try_from_secs!` macro to decode float bits, classify negative and too-large/NaN values, and round fractional seconds to nanoseconds with ties-to-even behavior. `Debug` formatting chooses units based on magnitude, emits seconds/milliseconds/microseconds/nanoseconds, supports precision and width, and carefully rounds decimal output.

## Dependencies

The file depends on formatting, iterator `Sum`, arithmetic traits, and `crate::num::niche_types::Nanoseconds` for a compact validated nanosecond field. It uses primitive checked arithmetic and float bit decomposition rather than external time facilities.

## Integration Points

`Duration` is the shared core type used by `std::time::Instant`, `SystemTime`, timeouts, sleeps, and many APIs that need non-negative spans. The `rustc_diagnostic_item = "Duration"` attribute makes it visible to compiler diagnostics. `Debug` output is the canonical human-readable core formatting because `Duration` intentionally has no `Display` implementation.

## Risks

The invariant `0 <= nanos < 1_000_000_000` is critical because many methods rely on unchecked `Nanoseconds` construction after local arithmetic proofs. Overflow boundaries are subtle for `Duration::MAX`, nanosecond carry, `from_nanos_u128`, and iterator summation. Floating-point conversion is high-risk because it must classify NaN/infinity/overflow, round subnanosecond values, and preserve historical results. Debug formatting has rounding and padding edge cases, including possible carry into `u64::MAX + 1` during display only.

## Test and Build Signals

Useful signals are `coretests` time tests, doctests embedded in the API docs, const-eval tests for const-stable functions, and formatting tests for `Debug` precision/width. Boundary cases should include zero, one nanosecond, one-second carry, `Duration::MAX`, division by zero, checked versus saturating behavior, and float tie rounding.
