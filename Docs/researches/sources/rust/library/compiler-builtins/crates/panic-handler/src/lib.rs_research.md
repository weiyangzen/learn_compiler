# Research: sources/rust/library/compiler-builtins/crates/panic-handler/src/lib.rs

## Purpose

This file provides the actual `#![no_std]` panic handler used by test builds that otherwise lack one.

## Important APIs/Data Structures

The only API is `#[panic_handler] fn panic(_: &core::panic::PanicInfo<'_>) -> !`, implemented as an infinite loop.

## Control Flow

If a panic occurs, control enters the handler and never returns. No formatting, logging, unwinding, allocation, or platform calls are attempted.

## Dependencies

Dependencies are limited to `core::panic::PanicInfo` and the compiler-recognized `#[panic_handler]` attribute.

## Integration Points

It integrates at link time by satisfying the panic handler requirement for no_std binaries or tests.

## Risks

The handler intentionally hangs on panic, so it is unsuitable for diagnostics. Multiple panic handlers in one final binary would cause link or compile errors.

## Test/Build Signals

The signal is successful no_std linking. Runtime behavior is only observable as a non-returning loop on panic.
