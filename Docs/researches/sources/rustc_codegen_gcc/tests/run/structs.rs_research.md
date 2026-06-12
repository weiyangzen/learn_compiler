# Research: sources/rustc_codegen_gcc/tests/run/structs.rs

## Purpose

This fixture checks simple struct construction and field access.

## Important APIs and Data Structures

Important items are structs `Test` and `Two`, helper `one`, and field reads.

## Control Flow

`main` constructs two structs and prints their fields.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is struct field layout or aggregate initialization failure.

## Test and Build Signals

Expected stdout is `1` and `2`, with status 0.
