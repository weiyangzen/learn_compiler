# Research: sources/rustc_codegen_gcc/tests/run/core-float.rs

## Purpose

This fixture checks selected floating-point behavior extracted from libcore tests.

## Important APIs and Data Structures

Important APIs are `f32::exp`, `f32::abs`, `std::intrinsics::fabs`, bit equality helpers, approximate equality helpers, constants for infinity, zero, one, and NaN.

## Control Flow

`main` runs `test_abs` and `test_exp`, comparing exact bit patterns for special cases and approximate values for exponentials.

## Dependencies

The fixture depends on the standard library, rustc, and the GCC backend's lowering for the language features used in the file.

## Integration Points

It integrates with `tests/lang_tests.rs` or related run harnesses as a runtime fixture with expectations encoded in leading comments.

## Risks

The risk is libm/builtin lowering or intrinsic `fabs` producing incorrect NaN, signed zero, or infinity behavior.

## Test and Build Signals

Expected status is 0.
