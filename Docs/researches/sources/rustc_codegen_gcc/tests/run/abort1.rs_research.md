# Research: sources/rustc_codegen_gcc/tests/run/abort1.rs

## Purpose

This no-core runtime fixture checks direct lowering of `intrinsics::abort` from a diverging helper.

## Important APIs and Data Structures

Important items are `test_fail() -> !`, `intrinsics::abort`, and an unmangled C `main`.

## Control Flow

`main` calls `test_fail`, which aborts immediately; any later return is unreachable.

## Dependencies

The fixture depends on `mini_core`, no-core/no-std support, the GCC backend, C ABI entry-point conventions, and libc declarations when it prints or exits.

## Integration Points

It integrates with the lang-test run harness, which compiles it with `mini_core` and checks the leading `// Run-time:` expectations.

## Risks

The risk is abort being mis-lowered as a normal return or losing the signal behavior.

## Test and Build Signals

The expected signal is process termination by signal.
