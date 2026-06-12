# Research: sources/rustc_codegen_gcc/tests/run/abort2.rs

## Purpose

This fixture checks abort inside a function with a nominal integer return type.

## Important APIs and Data Structures

Important items are `fail() -> i32`, `intrinsics::abort`, and unreachable integer returns.

## Control Flow

`main` calls `fail`; `fail` aborts before returning `0`.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is unreachable code after abort confusing return-value or control-flow lowering.

## Test and Build Signals

The expected runtime signal is abnormal termination.
