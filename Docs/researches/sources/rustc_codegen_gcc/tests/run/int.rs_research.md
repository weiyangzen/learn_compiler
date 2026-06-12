# Research: sources/rustc_codegen_gcc/tests/run/int.rs

## Purpose

This broad integer fixture checks shifts, checked/wrapping/overflowing/saturating arithmetic, casts, and operations across integer widths including 128-bit values.

## Important APIs and Data Structures

Important APIs are `std::hint::black_box`, the `check!`, `check_ops32`, `check_ops64`, and `check_ops128` macros, integer associated methods, and const expected values.

## Control Flow

`main` expands macro-driven cases for multiple integer types, comparing runtime operation results with compile-time expected values.

## Dependencies

The fixture depends on the standard library, rustc, and the GCC backend's lowering for the language features used in the file.

## Integration Points

It integrates with `tests/lang_tests.rs` or related run harnesses as a runtime fixture with expectations encoded in leading comments.

## Risks

The risk is incorrect lowering of wide shifts, overflow flags, saturating arithmetic, or casts, especially for 64-bit and 128-bit operations.

## Test and Build Signals

Expected status is 0 when all integer operation checks pass.
