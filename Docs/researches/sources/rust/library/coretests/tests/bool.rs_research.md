# Research: sources/rust/library/coretests/tests/bool.rs

## Purpose

Tests boolean ordering, bit operations, negation, and conversion helpers to `Option` and `Result`.

## Important APIs and Data Structures

Important APIs are `Ordering::{Less, Equal, Greater}`, `BitAnd`, `BitOr`, `BitXor`, boolean comparison methods, `then`, `then_some`, and `ok_or`-style conversions.

## Control Flow

Tests assert ordering relationships for `false` and `true`, trait method results for bitwise operations, `!` behavior, lazy/eager option conversion, and result conversion behavior using a `const fn zero` helper.

## Dependencies

Depends on `core::cmp::Ordering` and `core::ops` boolean operation traits.

## Integration Points

Included in coretests for primitive bool API behavior.

## Risks

Lazy conversion tests must ensure closures are or are not evaluated as intended. Because bool is primitive, failures usually indicate compiler or core trait regressions.

## Test and Build Signals

Test signal is passing assertions for ordering, bit traits, not, option, and result conversions.
