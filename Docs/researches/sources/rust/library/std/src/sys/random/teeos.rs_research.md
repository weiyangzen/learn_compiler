# Research: sources/rust/library/std/src/sys/random/teeos.rs

## Purpose
Provides random bytes through TeeOS trusted execution APIs.

## Important APIs and Data Structures
Exports `fill_bytes` and declares external `TEE_GenerateRandom`.

## Control Flow
`fill_bytes` passes the destination pointer and length to `TEE_GenerateRandom`.

## Dependencies
Depends on TeeOS C ABI and libc `size_t`.

## Integration Points
Selected by `random/mod.rs` for `target_os = "teeos"`.

## Risks
No error channel is observed from the external call; the backend assumes completion.

## Test and Build Signals
Target build and runtime smoke tests are the main signals.
