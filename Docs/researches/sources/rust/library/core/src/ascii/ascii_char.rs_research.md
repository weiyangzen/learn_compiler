# Research: sources/rust/library/core/src/ascii/ascii_char.rs

## Purpose

`ascii/ascii_char.rs` defines the unstable `AsciiChar` enum, representing exactly the 128 Unicode Basic Latin code points U+0000 through U+007F. It provides checked and unchecked construction, conversion to byte/char/string views, ASCII case operations, classification predicates, escaping, formatting, and slice views as UTF-8.

## Important APIs and Data Structures

- `#[repr(u8)] pub enum AsciiChar` has one variant for every ASCII code point, from `Null = 0` to `Delete = 127`.
- Constants `MIN` and `MAX` bound the valid range.
- Constructors are `from_u8`, unsafe `from_u8_unchecked`, `digit`, and unsafe `digit_unchecked`.
- Conversions include `to_u8`, `to_char`, `as_str`, `From<AsciiChar>` for unsigned integer types and `char`, `[AsciiChar]::as_str`, and `[AsciiChar]::as_bytes`.
- Case APIs include `to_uppercase`, `to_lowercase`, `eq_ignore_case`, `make_uppercase`, and `make_lowercase`.
- Classification APIs delegate to `u8` ASCII predicates: alphabetic, uppercase, lowercase, alphanumeric, digit, octdigit, hexdigit, punctuation, graphic, whitespace, and control.
- `escape_ascii` returns the top-level `ascii::EscapeDefault`.
- `Display` writes the one-character string view; `Debug` emits quoted printable, short escape, or hex escape forms.

## Control Flow

Checked constructors validate the numeric domain before calling the unchecked transmute path. `digit` validates `d < 10` and then calls `digit_unchecked`, which uses `assert_unsafe_precondition!` and unchecked addition from `b'0'` before converting to `AsciiChar`. Case and classification methods convert to `u8`, use existing ASCII byte methods, and convert back only when the result is guaranteed to remain ASCII.

Single-character string views use `slice::from_ref(self).as_str()`. Slice string views cast an `[AsciiChar]` slice pointer to `str`, relying on the enum's one-byte representation and the fact that every ASCII byte is valid one-byte UTF-8. Debug formatting builds short `[AsciiChar; 6]` buffers for quoted output and writes their valid prefix as a string.

## Dependencies

The file depends on `crate::mem::transmute` for unchecked enum construction, `assert_unsafe_precondition!` for unsafe precondition checking, `fmt` for formatting, `crate::slice::from_ref`, byte ASCII predicate and case methods, and the parent module's `escape_default`. It also uses array ASCII conversion in the debug hex digit table through `as_ascii().unwrap()`.

## Integration Points

The parent `ascii.rs` re-exports `AsciiChar` as unstable `ascii::Char`. The type is intended to interoperate with `str` at zero validation cost, and its slice methods make `[ascii::Char]` directly viewable as UTF-8. Its escape behavior is tied to `ascii::escape_default`, and its debug formatting mirrors Rust-style character escape expectations.

## Risks

The enum must never contain values above 127; violating unchecked constructor preconditions is immediate undefined behavior. The `repr(u8)` layout and exhaustive 0..=127 variants are required for pointer casts to `str` and `[u8]` to be sound. `digit_unchecked` has deliberately documented loose but still unsafe preconditions, so its assertion and unchecked arithmetic must stay aligned. Stabilization risk is high because variant names, formatting, whitespace definitions, and octdigit feature interactions become public commitments.

## Test and Build Signals

Signals include exhaustive construction tests for 0..=127 and rejection of 128..=255, conversions to `u8`, integer types, `char`, and `str`, all case-mapping and classification predicates, `digit` and unsafe precondition checks, `escape_ascii`, slice `as_str` and `as_bytes`, and `Display`/`Debug` output for printable, control, quote, backslash, and NUL characters. Miri or UB-check tests are useful for unchecked constructors and slice casts.
