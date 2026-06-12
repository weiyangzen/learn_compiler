# Research: sources/rustc_codegen_gcc/tests/run/operations.rs

## Purpose

This fixture checks basic integer arithmetic in no-core mode.

## Important APIs and Data Structures

Important items are addition, subtraction, multiplication, `argc`, and `printf`.

## Control Flow

`main` prints `40 + argc`, `40 - argc`, and `10 * argc`.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is simple arithmetic or ABI passing for `argc` being wrong.

## Test and Build Signals

Expected stdout is `41`, `39`, and `10`.
