# Research: sources/rustc_codegen_gcc/tests/run/gep.rs

## Purpose

This fixture checks pointer offset/GEP lowering for tuple pointers.

## Important APIs and Data Structures

Important APIs are raw pointer creation from `&mut (i32, i32)` and `wrapping_offset(10)`.

## Control Flow

`main` creates a tuple, casts it to a raw pointer, computes a wrapping offset, and prints the pointer for smoke coverage.

## Dependencies

The fixture depends on the standard library, rustc, and the GCC backend's lowering for the language features used in the file.

## Integration Points

It integrates with `tests/lang_tests.rs` or related run harnesses as a runtime fixture with expectations encoded in leading comments.

## Risks

The risk is pointer arithmetic or aggregate element stride being misrepresented in GCC IR.

## Test and Build Signals

Expected status is 0; this file is skipped by non-`master` filters in the test harness.
