# Research: sources/rustc_codegen_gcc/tests/hello-world/mylib/src/lib.rs

## Purpose

This library supplies a small cross-crate function for the hello-world Cargo smoke test.

## Important APIs and Data Structures

The important API is `pub fn my_func(a: i32, b: i32) -> i32`, using a mutable accumulator and a range loop.

## Control Flow

`my_func` initializes `res` to `a`, iterates `for i in a..b`, adds each `i`, and returns the accumulated result.

## Dependencies

It depends only on the Rust standard library and normal Cargo library compilation.

## Integration Points

It integrates with the parent `hello_world` binary through the local path dependency and exercises cross-crate symbol/codegen behavior.

## Risks

The risk is small but useful: range-loop or cross-crate linking changes could make the smoke test fail even though the code is simple.

## Test and Build Signals

The signal is the parent binary printing the expected result of `my_func(5, 10)` under debug/release LTO profiles.
