# Research: sources/rustc_codegen_gcc/tests/run/exit_code.rs

## Purpose

This fixture checks returning a nonzero status from C `main`.

## Important APIs and Data Structures

The important API is an unmangled C `main` returning `1`.

## Control Flow

`main` returns 1 directly.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is entry-point return value lowering being ignored or widened incorrectly.

## Test and Build Signals

Expected runtime status is 1.
