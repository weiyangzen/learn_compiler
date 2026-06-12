# Research: sources/rust/library/coretests/benches/pattern.rs

## Purpose

Benchmarks string prefix and suffix matching with `char` versus `&str` patterns.

## Important APIs and Data Structures

Important benchmarks are `starts_with_char`, `starts_with_str`, `ends_with_char`, and `ends_with_str`, all using the same fixed ASCII text.

## Control Flow

Each benchmark black-boxes the text once and then runs 1,024 repeated `starts_with` or `ends_with` calls inside each iteration.

## Dependencies

Depends on `test::{Bencher, black_box}` and `str` pattern APIs.

## Integration Points

Loaded by `benches/lib.rs`; it provides performance coverage for pattern dispatch in core string methods.

## Risks

The suffix checks search for `k` on a string ending in `d`, so they measure negative suffix results. The single-character string and char cases are narrow and ASCII-only.

## Test and Build Signals

Build signal is successful compilation of pattern overloads. Runtime signal is four benchmark timings for prefix/suffix and char/string pattern combinations.
