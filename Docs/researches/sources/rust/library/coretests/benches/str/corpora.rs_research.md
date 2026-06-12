# Research: sources/rust/library/coretests/benches/str/corpora.rs

## Purpose

Defines shared string corpora for string benchmarks, covering English, Chinese, Russian, and emoji text at several sizes.

## Important APIs and Data Structures

Important macros are `repeat8!` and `define_consts!`. Important modules are `en`, `zh`, `ru`, and `emoji`, each exposing `TINY`, `SMALL`, `MEDIUM`, `LARGE`, and `HUGE` string constants.

## Control Flow

The file has no runtime control flow. Macros expand medium literals into larger repeated constants at compile time.

## Dependencies

Depends only on Rust compile-time string concatenation through `concat!` and module constants.

## Integration Points

Consumed by `char_count.rs`, `eq_ignore_ascii_case.rs`, `iter.rs`, and potentially other string benchmarks under `str.rs`.

## Risks

Large constants increase compile-time data size. Emoji text includes complex multi-codepoint sequences, so byte length, char count, and user-perceived character count differ significantly.

## Test and Build Signals

Build signal is successful constant expansion. Test/build consumers signal correctness by compiling and using the exposed corpus constants.
