# Research: sources/rustc_codegen_gcc/tests/run/volatile.rs

## Purpose

This fixture checks volatile reads of a struct containing a pointer and function pointer.

## Important APIs and Data Structures

Important APIs are `MaybeUninit`, `write`, `assume_init`, raw pointer cast, `read_volatile`, and `Debug` formatting.

## Control Flow

`main` initializes a `&Struct`, reads the underlying struct volatile through a raw pointer, and prints it.

## Dependencies

The fixture depends on the standard library, rustc, and the GCC backend's lowering for the language features used in the file.

## Integration Points

It integrates with `tests/lang_tests.rs` or related run harnesses as a runtime fixture with expectations encoded in leading comments.

## Risks

The risk is volatile aggregate reads or function-pointer fields being lowered incorrectly.

## Test and Build Signals

Expected status is 0.
