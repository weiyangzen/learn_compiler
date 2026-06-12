# Research: sources/rustc_codegen_gcc/tests/run/exit.rs

## Purpose

This fixture checks foreign `exit` calls and process status propagation.

## Important APIs and Data Structures

Important items are libc `exit(2)` and an unreachable return after it.

## Control Flow

`main` calls `libc::exit(2)` and should not return normally.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is extern call ABI or noreturn behavior being mishandled.

## Test and Build Signals

Expected runtime status is 2.
