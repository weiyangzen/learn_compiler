# Research: sources/rust/library/core/src/num/traits.rs

## Purpose

This file defines internal numeric conversion traits used to express primitive integer truncation and widening relationships. The traits are unstable implementation details and provide unchecked, saturating, and checked truncation paths plus widening conversions.

The implementation is generated over selected primitive integer pairs and uses compile-time assertions to prevent invalid size relationships.

## Important APIs/Data Structures

- `pub const trait TruncateTarget<Target>`: sealed trait for source types that can be truncated to `Target`. It exposes hidden methods `internal_truncate`, `internal_saturating_truncate`, and `internal_checked_truncate`.
- `pub const trait WidenTarget<Target>`: sealed trait for source types that can be widened to `Target`. It exposes hidden method `internal_widen`.
- `impl_truncate!`: macro that implements `TruncateTarget` for source-target pairs after asserting `size_of::<from>() >= size_of::<to>()`.
- `impl_widen!`: macro that implements `WidenTarget` for source-target pairs after asserting `size_of::<from>() <= size_of::<to>()`.

## Control Flow

The traits are declared first, both unstable and sealed through `crate::sealed::Sealed`. `impl_truncate!` expands each declared pair into a const assertion and an impl. Plain truncation uses `self as _`; saturating truncation compares against target `MIN` and `MAX` cast to the source type; checked truncation returns `None` if either bound would be exceeded.

`impl_widen!` follows the same pattern but only emits `internal_widen`, which is a direct cast. The implementation lists cover unsigned-to-unsigned and signed-to-signed relationships only. `usize`/`isize` are limited to conservative relationships plus smaller fixed-width truncation targets.

## Dependencies

The file depends on `crate::sealed::Sealed`, `Option`, primitive integer casts and associated `MIN`/`MAX` constants, `size_of`, const traits, and unstable const feature attributes. It does not import external modules.

## Integration Points

These traits are internal plumbing for numeric APIs that need type-directed widening or truncation without exposing a public conversion trait. Because they are sealed and unstable under `num_internals`, only core/std internals can rely on them.

The conversion methods likely integrate with integer APIs that need generic conversion behavior while preserving const evaluation. Their hidden method names signal that callers should be library internals or generated code rather than end users.

## Risks

The saturating and checked truncation logic casts target bounds to the source type. This is straightforward for the same signedness pairs present in the macro lists, but extending the macros to cross-signed conversions would need careful review because bound casts could become lossy or misleading.

Pointer-sized integer handling is intentionally conservative. The compile-time size assertions protect against invalid relationships, but API availability can still differ across target widths. Any new `usize` or `isize` pair must be validated on all supported pointer widths.

Because these are const traits with unstable feature gates, changes can affect const-eval behavior and internal compiler/library expectations even though the traits are not stable public APIs.

## Test/Build Signals

The primary build signals are the const assertions inside the macros and successful compilation on 16-, 32-, and 64-bit targets. Tests should cover normal truncation, saturating truncation at both bounds, checked truncation returning `None`, and widening preserving values.

Additional validation should include const-context use of the trait methods, feature-gate/stability checks for `num_internals` and `integer_widen_truncate`, and target matrix builds that exercise the `usize` and `isize` pair lists.
