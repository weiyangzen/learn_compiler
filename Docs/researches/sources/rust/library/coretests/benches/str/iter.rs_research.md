# Research: sources/rust/library/coretests/benches/str/iter.rs

## Purpose

Benchmarks advancing a `str::Chars` iterator by different counts over a Russian corpus string.

## Important APIs and Data Structures

Important benchmarks are `chars_advance_by_1000`, `chars_advance_by_0010`, and `chars_advance_by_0001`.

## Control Flow

Each benchmark black-boxes `corpora::ru::LARGE`, creates a `chars()` iterator, and calls `advance_by` with the configured count inside `Bencher::iter`.

## Dependencies

Depends on `test::{Bencher, black_box}` and `super::corpora`.

## Integration Points

Included by `str.rs`. It specifically measures UTF-8 iterator skipping over non-ASCII text.

## Risks

Only forward advancement is covered, and the selected corpus has mostly Cyrillic text. Results may differ for ASCII or emoji-heavy strings.

## Test and Build Signals

Build signal is availability of `Iterator::advance_by`. Runtime signal is benchmark timing for small, medium, and large advance counts.
