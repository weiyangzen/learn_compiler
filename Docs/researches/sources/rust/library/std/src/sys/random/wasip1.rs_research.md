# Research: sources/rust/library/std/src/sys/random/wasip1.rs

## Purpose
Provides random bytes for WASI preview 1.

## Important APIs and Data Structures
Exports `fill_bytes(&mut [u8])`.

## Control Flow
Calls `wasip1::random_get` with the destination pointer and length, expecting success.

## Dependencies
Depends on the `wasip1` API.

## Integration Points
Selected by `random/mod.rs` for WASI target env p1.

## Risks
Failure panics through `expect`. The unsafe call relies on the destination slice being valid for writes.

## Test and Build Signals
No local tests; WASI p1 runtime tests validate it.
