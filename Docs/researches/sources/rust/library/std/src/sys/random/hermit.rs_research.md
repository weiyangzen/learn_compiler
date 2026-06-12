# Research: sources/rust/library/std/src/sys/random/hermit.rs

## Purpose
Provides random bytes for Hermit using the Hermit ABI entropy call.

## Important APIs and Data Structures
Exports `fill_bytes(&mut [u8])`.

## Control Flow
Loops while bytes remain, calling `hermit_abi::read_entropy`, asserting success, and advancing by the number of bytes returned.

## Dependencies
Depends on `hermit_abi`.

## Integration Points
Selected by `random/mod.rs` for `target_os = "hermit"`.

## Risks
The loop assumes positive progress on success. Failure panics.

## Test and Build Signals
No local tests; Hermit target builds and runtime tests validate it.
