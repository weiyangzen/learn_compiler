# Research: sources/rust/library/std/src/sys/pipe/motor.rs

## Purpose

This file defines the Motor OS pipe type alias but currently reports pipe creation as unsupported.

## Important APIs/Data Structures

`Pipe` is aliased to `FileDesc`. The public `pipe` function returns an unsupported platform error.

## Control Flow

Calling `pipe` immediately returns `Err(io::Error::UNSUPPORTED_PLATFORM)`.

## Dependencies

The file depends on `io` and `crate::sys::fd::FileDesc`.

## Integration Points

`sys/pipe/mod.rs` selects this module for `target_os = "motor"`. Motor process spawning may still request runtime-made pipes through `moto_rt`, but this standalone std pipe API is unavailable.

## Risks

Code that assumes process pipe support implies general pipe creation will fail on Motor. The alias must still match the process module's `ChildPipe` expectations.

## Test/Build Signals

Build signals are Motor target compilation. Tests should verify `pipe` returns the unsupported error and that process stdio behavior handles this limitation.
