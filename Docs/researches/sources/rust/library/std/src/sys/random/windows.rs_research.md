# Research: sources/rust/library/std/src/sys/random/windows.rs

## Purpose
Provides random bytes on Windows using modern `ProcessPrng` or `RtlGenRandom` for Win7.

## Important APIs and Data Structures
Exports `fill_bytes(&mut [u8])`, with cfg-specific implementations.

## Control Flow
On non-Win7 targets, `fill_bytes` calls `ProcessPrng` once and debug-asserts `TRUE`. On Win7, it loops over chunks capped at `u32::MAX`, calls `RtlGenRandom`, asserts success, and advances the slice.

## Dependencies
Depends on Windows C bindings in `crate::sys::c`.

## Integration Points
Selected by `random/mod.rs` for Windows.

## Risks
The modern path relies on documented infallibility and only debug-asserts. The Win7 path must chunk very large slices.

## Test and Build Signals
No local tests; Windows target builds and runtime random tests validate behavior.
