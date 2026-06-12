# Research: sources/rust/library/coretests/benches/str.rs

## Purpose

Coordinates string benchmarks and directly measures UTF-8 validation for an emoji byte string.

## Important APIs and Data Structures

Important modules are `char_count`, `corpora`, `debug`, `eq_ignore_ascii_case`, and `iter`. The local benchmark is `str_validate_emoji`, which calls `str::from_utf8`.

## Control Flow

At compile time the file imports child modules. At runtime, `str_validate_emoji` black-boxes an emoji string's bytes and validates them as UTF-8 inside the benchmark iteration.

## Dependencies

Depends on `std::str`, `test::{Bencher, black_box}`, and sibling string benchmark modules.

## Integration Points

Loaded by `benches/lib.rs` as `mod str;`. It is the aggregation point for string corpus, debug formatting, char count, iterator, and case-insensitive equality benches.

## Risks

The direct validation benchmark uses one valid emoji sequence only, so invalid UTF-8 and mixed-language corpora are covered elsewhere or not at all.

## Test and Build Signals

Build signal is successful child module resolution. Runtime signal is benchmark discovery for `str_validate_emoji` and all child string benches.
