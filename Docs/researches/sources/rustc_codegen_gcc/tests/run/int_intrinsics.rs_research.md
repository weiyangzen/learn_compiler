# Research: sources/rustc_codegen_gcc/tests/run/int_intrinsics.rs

## Purpose

This fixture checks integer count-leading-zeroes and count-trailing-zeroes intrinsics across widths from `u8` through `u128`.

## Important APIs and Data Structures

Important APIs are `#[rustc_intrinsic]` declarations for `ctlz` and `cttz`, `std::intrinsics::black_box`, and macro-driven result code accounting.

## Control Flow

`main` increments a failure code before each check and returns that code if an intrinsic result differs from the expected value; otherwise it returns 0.

## Dependencies

The fixture depends on the standard library, rustc, and the GCC backend's lowering for the language features used in the file.

## Integration Points

It integrates with `tests/lang_tests.rs` or related run harnesses as a runtime fixture with expectations encoded in leading comments.

## Risks

The risk is zero-input semantics or 128-bit intrinsic lowering being wrong.

## Test and Build Signals

Expected runtime status is 0.
