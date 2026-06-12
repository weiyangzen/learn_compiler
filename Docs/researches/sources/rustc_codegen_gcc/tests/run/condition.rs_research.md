# Research: sources/rustc_codegen_gcc/tests/run/condition.rs

## Purpose

This fixture checks conditional branches and integer `match` lowering.

## Important APIs and Data Structures

Important items are an `if argc == 1`, a `match argc`, byte string literals, and `printf`.

## Control Flow

`main` conditionally prints `true`, selects a byte string by match arm, and prints it.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is switch/int match lowering or branch condition errors.

## Test and Build Signals

Expected stdout is `true` and `1`, with status 0.
