# Research: sources/rust/library/coretests/benches/str/char_count.rs

## Purpose

Benchmarks multiple ways to count Unicode scalar values in UTF-8 strings across language and size corpora.

## Important APIs and Data Structures

Important APIs are the `define_benches!` macro and helper functions `libcore`, `utf8_is_cont_byte`, `filter_count_cont_bytes`, `iterator_increment`, and `manual_char_len`.

## Control Flow

The macro expands each counting strategy over English, Chinese, Russian, and emoji corpora at tiny through huge sizes. Each benchmark copies the input to a `String`, black-boxes it as `&str`, records input bytes, and runs the selected counting method.

## Dependencies

Depends on `test::{Bencher, black_box}` and `super::corpora::*`.

## Integration Points

Included by `str.rs`. It provides performance comparisons for `s.chars().count()` against continuation-byte and manual UTF-8 scanning approaches.

## Risks

Manual UTF-8 scanning assumes valid UTF-8 because inputs are `&str`. Counting code is benchmark-only and not a correctness oracle for invalid byte streams.

## Test and Build Signals

Build signal is successful expansion for all corpus modules and sizes. Runtime signal is benchmark timing for four strategies across all language/size combinations.
