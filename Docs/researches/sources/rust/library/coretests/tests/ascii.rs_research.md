# Research: sources/rust/library/coretests/tests/ascii.rs

## Purpose

Tests ASCII methods on integers, byte slices, strings, chars, and escape iterators.

## Important APIs and Data Structures

Important APIs include `is_ascii`, `to_ascii_uppercase`, `to_ascii_lowercase`, `make_ascii_lowercase`, `make_ascii_uppercase`, `eq_ignore_ascii_case`, ASCII classification predicates, `escape_ascii`, const ASCII methods, and `from_u32`.

## Control Flow

The tests check conversion and comparison behavior, type inference, classification across positive and negative byte sets using helper macros, alignment-sensitive `is_ascii` coverage, const-evaluable calls, iterator behavior, and invalid byte handling.

## Dependencies

Depends on `core::char::from_u32`, built-in ASCII extension methods, and local `assert_all!`/`assert_none!` macros.

## Integration Points

Part of the coretests suite for ASCII-specific APIs and a correctness companion to the ASCII benchmarks.

## Risks

Classification tables must stay synchronized with ASCII definitions. The alignment test intentionally scans offsets and lengths, making it sensitive to implementation optimizations.

## Test and Build Signals

Test signal is passing classification, conversion, const, escape iterator, and invalid-byte tests.
