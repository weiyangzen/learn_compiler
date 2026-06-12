# Research: sources/rustc_codegen_gcc/tests/run/fun_ptr.rs

## Purpose

This fixture checks Rust function pointer calls in no-core mode.

## Important APIs and Data Structures

Important items are `i16_as_i8`, `call_func(fn(i16) -> i8, i16)`, and `printf`.

## Control Flow

`main` passes `i16_as_i8` to `call_func`, casts the result, and prints it.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is function pointer ABI or integer truncation mismatch.

## Test and Build Signals

Expected stdout is `1`, with status 0.
