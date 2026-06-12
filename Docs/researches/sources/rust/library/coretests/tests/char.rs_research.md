# Research: sources/rust/library/coretests/tests/char.rs

## Purpose

Tests `char` conversion, parsing, Unicode classification, case mapping, escaping, UTF encoding/decoding, iterator specialization, and panic conditions.

## Important APIs and Data Structures

Important APIs are `char::from_u32`, `CharCase`, `FromStr for char`, classification methods, `to_digit`, `to_lowercase`, `to_uppercase`, escape iterators, `encode_utf8`, `encode_utf16`, `decode_utf16`, `len_utf16`, and ASCII conversion checks.

## Control Flow

Tests cover valid/invalid scalar conversions, cased/lower/title/upper predicates, whitespace/control/numeric predicates, digit conversion, Unicode case expansions, escape output, UTF-8/UTF-16 buffers, decode errors and size hints, iterator specialization behavior, and expected panics for invalid radix or too-small buffers.

## Dependencies

Depends on `std::char::{self, CharCase}`, `std::str`, and `std::str::FromStr`.

## Integration Points

Included in coretests as the main correctness suite for scalar-value APIs.

## Risks

Some Unicode table scans are ignored under Miri for speed. Unicode data changes can affect classification and case-mapping expectations.

## Test and Build Signals

Test signal is passing char API tests, cfg-managed Miri skips, and expected panic tests for invalid radix and buffer sizes.
