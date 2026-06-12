# Research: sources/rustc_codegen_gcc/tests/run/always_inline.rs

## Purpose

This fixture checks recursive and mutually recursive `#[inline(always)]` functions.

## Important APIs and Data Structures

Important items are `fib`, `fib_a`, `fib_b`, `#[inline(always)]`, and `intrinsics::abort` for mismatch.

## Control Flow

`main` compares `fib(2)` and `fib_a(2)` and returns 0 when both inlined paths agree.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is inline attribute handling or recursive call lowering changing behavior.

## Test and Build Signals

The expected status is 0.
