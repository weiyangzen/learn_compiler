# Research: sources/rustc_codegen_gcc/tests/run/float.rs

## Purpose

This fixture checks float-to-integer casts, especially NaN and saturation edge cases.

## Important APIs and Data Structures

Important APIs are `std::hint::black_box`, compile-time `EXPECTED` constants, casts from `f32`/`f64` to signed, unsigned, and 128-bit integers.

## Control Flow

`main` runs `check!` cases that compare runtime cast results against const-evaluated expected values.

## Dependencies

The fixture depends on the standard library, rustc, and the GCC backend's lowering for the language features used in the file.

## Integration Points

It integrates with `tests/lang_tests.rs` or related run harnesses as a runtime fixture with expectations encoded in leading comments.

## Risks

The risk is GCC conversion semantics differing from Rust's saturating float-to-int casts, especially for NaN and min/max values.

## Test and Build Signals

Expected status is 0.
