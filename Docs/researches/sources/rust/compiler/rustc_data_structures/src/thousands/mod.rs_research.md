# Research: sources/rust/compiler/rustc_data_structures/src/thousands/mod.rs

## Purpose

This module provides a small local alternative to the `thousands` crate, formatting large numbers with underscore group separators for readable compiler output.

## Important APIs/Data Structures

The central helper is `format_with_underscores(String) -> String`. Public functions are `usize_with_underscores`, `isize_with_underscores`, and `f64p1_with_underscores`.

## Control Flow

The helper skips a leading minus sign, finds the first non-digit after that point, and inserts underscores every three digits within the integer portion. Integer functions format the input normally first. The float function formats with one decimal place before inserting separators only into the integer part.

## Dependencies

This file uses only the Rust standard formatting machinery and its sibling test module under `#[cfg(test)]`.

## Integration Points

The functions are utility formatting helpers for diagnostics, logging, profiling, or other compiler text output that wants Rust-style numeric grouping.

## Risks

The implementation is ASCII-oriented and uses `char::is_digit(10)` over formatted strings. It deliberately stops at decimal points, exponent markers, or other non-digits, so it is not locale-aware and should not be used for localized presentation.

## Test/Build Signals

The sibling tests cover empty strings, signs, decimals, exponent-like suffixes, integer ranges, and one-decimal float rounding. Build success confirms no external crate is needed.
