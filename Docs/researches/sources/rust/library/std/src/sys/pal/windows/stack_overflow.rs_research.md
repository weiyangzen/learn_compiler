# Research: sources/rust/library/std/src/sys/pal/windows/stack_overflow.rs

## Purpose

This file installs normal Windows stack overflow support for std when UWP and immediate-abort panic modes are not selected. It reserves emergency stack space and prints a thread-aware diagnostic when Windows reports a stack overflow exception.

## Important APIs/Data Structures

The public functions are `reserve_stack` and `init`. The internal `vectored_handler` is an `extern "system"` Windows vectored exception handler that inspects `EXCEPTION_POINTERS`.

## Control Flow

`init` registers `vectored_handler` with `AddVectoredExceptionHandler`, then calls `reserve_stack` for the main thread. `reserve_stack` calls `SetThreadStackGuarantee`. On an exception, `vectored_handler` checks `ExceptionCode` for `EXCEPTION_STACK_OVERFLOW`, prints the current Rust thread name and OS thread id, and continues the OS exception search.

## Dependencies

The file depends on Windows C exception APIs and constants, `crate::thread` for thread names and OS ids, and runtime panic printing macros.

## Integration Points

`pal/windows/mod.rs` selects this module as `stack_overflow` for supported Windows targets and calls `stack_overflow::init` during runtime initialization. Thread startup code can call `reserve_stack` for additional threads.

## Risks

The handler runs in an exceptional low-stack situation, so it must remain simple. Registration and stack guarantee failures are only debug assertions in release builds. Printing during exception handling may be constrained by runtime state.

## Test/Build Signals

Build signals are non-UWP Windows compilation. Runtime signals are debug-assert success for handler registration and stack guarantee calls, plus stack overflow tests that confirm the diagnostic path where the harness can safely induce overflow.
