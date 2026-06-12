# Research: sources/rust/library/coretests/tests/ascii_char.rs

## Purpose

Tests the unstable `core::ascii::Char` type's display, debug escaping, and extension into strings.

## Important APIs and Data Structures

Important APIs are `core::ascii::Char`, `fmt::Write`, `Char::CapitalH`, `Char::SmallI`, `Char::LineFeed`, `Char::Delete`, and `String::extend` over ASCII chars.

## Control Flow

Tests format ASCII chars with `{}` and `{:?}`, check control-character debug escapes, and extend a `String` from an array of ASCII chars.

## Dependencies

Depends on `core::ascii::Char` and `core::fmt::Write`.

## Integration Points

Included in coretests to validate the ASCII char abstraction separately from byte and `char` ASCII methods.

## Risks

The API is unstable and may change shape. Debug escape expectations are tied to current formatting rules for ASCII control characters.

## Test and Build Signals

Test signal is passing display/debug output assertions and string extension behavior.
