# Research: sources/rust/library/coretests/benches/str/eq_ignore_ascii_case.rs

## Purpose

Benchmarks `str::eq_ignore_ascii_case` for equal ASCII strings of several lengths.

## Important APIs and Data Structures

Important benchmarks are `bench_str_under_8_bytes_eq`, `bench_str_of_8_bytes_eq`, `bench_str_17_bytes_eq`, `bench_str_31_bytes_eq`, `bench_medium_str_eq`, and `bench_large_str_eq`.

## Control Flow

Each benchmark black-boxes two equal string slices and asserts `eq_ignore_ascii_case` inside `Bencher::iter`. Inputs range from a literal `foo` to English corpus medium and large strings.

## Dependencies

Depends on `test::{Bencher, black_box}` and `super::corpora::*`.

## Integration Points

Included by `str.rs`. It gives string comparison performance signals at boundaries relevant to word-sized or vectorized implementations.

## Risks

Only equal strings are measured; mismatches and non-ASCII bytes are not covered. The larger corpora are English text, so case-insensitive ASCII behavior dominates.

## Test and Build Signals

Build signal is successful access to corpus constants. Runtime signal is benchmark timing with assertions protecting the equal-case expectation.
