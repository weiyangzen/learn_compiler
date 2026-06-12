# Research: sources/rustc_codegen_gcc/tests/run/switchint_128bit.rs

## Purpose

This fixture checks `match`/switch lowering for 128-bit integers.

## Important APIs and Data Structures

Important items are `u128` constants, `intrinsics::black_box`, match arms for small and large values, and distinct return codes for failures.

## Control Flow

`main` matches a small `64_u128`, then a large 128-bit constant, ensuring lower-64-bit aliasing does not match incorrectly.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is switch lowering comparing only part of a 128-bit value or mishandling big constants.

## Test and Build Signals

Expected status is 0.
