# Research: sources/rustc_codegen_gcc/tests/run/closure.rs

## Purpose

This fixture checks closure capture and closure arguments in no-core mode.

## Important APIs and Data Structures

Important items are several closures capturing `argc` and/or accepting string and integer arguments.

## Control Flow

`main` creates and calls closures that print captured or passed values.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is closure environment layout or call ABI mismatch.

## Test and Build Signals

Expected stdout contains `Arg: 1`, `Argument: 1`, `String arg: 1`, `Int argument: 2`, and `Both args: 11`.
