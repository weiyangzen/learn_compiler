# Research: sources/rust/library/coretests/benches/char/methods.rs

## Purpose

Measures selected `char` method performance for digit conversion, ASCII case conversion, and Unicode case mapping over ASCII and non-ASCII ranges.

## Important APIs and Data Structures

Important data are `CHARS` and `RADIX`. Benchmarks call `char::to_digit`, `to_ascii_uppercase`, `to_ascii_lowercase`, `to_uppercase`, and `to_lowercase` through iterator pipelines with `black_box`.

## Control Flow

Each benchmark cycles fixed input data to 10,000 items. Digit benches map to `Option<u32>` and take `min`; case conversion benches either take `min` for ASCII scalar results or count Unicode case-mapping iterators for mixed ranges.

## Dependencies

Depends on `test::{Bencher, black_box}`, core `char` methods, and iterator adapters such as `cycle`, `take`, `map`, `zip`, and `count`.

## Integration Points

Included by `benches/char/mod.rs`, which is in turn included by the top-level benchmark crate. The benches provide performance coverage for core `char` APIs used by parser and formatting code.

## Risks

The data set is small and synthetic, so branch prediction may dominate. Unicode case mapping is sampled only over Latin-1 scalar values created from bytes, not full Unicode tables.

## Test and Build Signals

Build signal is successful expansion of `#[bench]` functions. Runtime signal is benchmark output for fixed radix, variable radix, ASCII-only, mixed, and non-ASCII case conversion paths.
