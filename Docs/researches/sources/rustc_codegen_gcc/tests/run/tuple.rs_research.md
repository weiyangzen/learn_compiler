# Research: sources/rustc_codegen_gcc/tests/run/tuple.rs

## Purpose

This fixture checks tuple construction and field projection.

## Important APIs and Data Structures

Important items are a three-field tuple and `test.0` access.

## Control Flow

`main` creates `(3, 1, 4)` and prints the first element.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is tuple layout or field offset calculation failure.

## Test and Build Signals

Expected stdout is `3`, with status 0.
