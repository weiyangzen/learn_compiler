# Research: sources/rust/library/coretests/benches/ascii.rs

## Purpose

Benchmarks ASCII byte classification, ASCII uppercase conversion strategies, and display formatting for escaped ASCII byte iterators in the coretests benchmark crate.

## Important APIs and Data Structures

Important pieces are `branchless_to_ascii_upper_case`, the `benches!` and `repeat!` macros, `ASCII_CASE_MASK`, `SHORT`, `MEDIUM`, `LONG`, `ASCII_UPPERCASE_MAP`, `AsciiCharacterClass`, `ASCII_CHARACTER_CLASS`, `ASCII_PATH`, and `RUST_INCANTATION`. Bench cases compare allocation-only overhead, byte reads, lookup tables, branchy range checks, branchless bit tricks, `make_ascii_uppercase`, fake SIMD over aligned `u32`/`u64`, and `u8::is_ascii*` predicates.

## Control Flow

The outer `benches!` macro expands each conversion/classification body into `short`, `medium`, and `long` benchmark modules. Each benchmark copies the selected string into a byte vector, exposes it as `&mut [u8]`, runs the candidate body through `black_box`, and returns the vector. The file then adds two explicit `escape_ascii` display benches that reuse a `String` buffer and write formatted iterator output.

## Dependencies

Depends on sibling `ascii/is_ascii.rs`, `std::fmt::Write`, `test::{Bencher, black_box}`, byte slice ASCII methods, `u8` ASCII predicates, and unsafe slice alignment APIs.

## Integration Points

This file is loaded by `benches/lib.rs` through the `ascii` module. Its constants are also imported by `ascii/is_ascii.rs` to run aligned/unaligned ASCII detection benchmarks over the same corpora.

## Risks

The fake SIMD benches are explicitly marked incorrect for some byte values because word-wise addition can carry between bytes. Unsafe `align_to_mut` is valid for byte storage but still makes correctness sensitive to per-lane arithmetic assumptions. The corpus is ASCII text, so it does not exercise non-ASCII conversion correctness.

## Test and Build Signals

Build signal is successful nightly benchmark compilation with `extern crate test`. Runtime signal is `cargo bench` style execution of the generated ASCII benchmark names, with `bencher.bytes` populated for throughput comparisons.
