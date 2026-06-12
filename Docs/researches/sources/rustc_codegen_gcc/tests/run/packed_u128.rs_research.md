# Research: sources/rustc_codegen_gcc/tests/run/packed_u128.rs

## Purpose

This fixture checks reading a `u128` field from a `repr(packed(1))` struct.

## Important APIs and Data Structures

Important items are `ScalarInt`, `#[repr(packed(1))]`, `intrinsics::black_box`, and `read_data(&ScalarInt)`.

## Control Flow

`main` builds an array of packed structs and calls `read_data` on the second element.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is unaligned 128-bit loads or packed field offsets being generated incorrectly.

## Test and Build Signals

Expected status is 0.
