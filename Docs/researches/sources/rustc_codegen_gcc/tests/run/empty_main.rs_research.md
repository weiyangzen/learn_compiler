# Research: sources/rustc_codegen_gcc/tests/run/empty_main.rs

## Purpose

This is the minimal no-core runtime smoke test.

## Important APIs and Data Structures

The important API is an unmangled C `main` returning `0`.

## Control Flow

`main` ignores its arguments and returns 0.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is backend startup/linkage failure even for an empty program.

## Test and Build Signals

Expected status is 0.
