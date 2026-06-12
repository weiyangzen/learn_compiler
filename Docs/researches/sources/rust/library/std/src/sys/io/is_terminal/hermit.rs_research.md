# Research: sources/rust/library/std/src/sys/io/is_terminal/hermit.rs

## Purpose
This file implements terminal detection for Hermit file descriptors.

## Important APIs/Data Structures
It defines `is_terminal(fd: &impl AsFd) -> bool`.

## Control Flow
The function borrows the file descriptor, extracts its raw fd, and calls `hermit_abi::isatty`.

## Dependencies
It depends on `AsFd`, `AsRawFd`, and `hermit_abi`.

## Integration Points
Selected by `sys/io/mod.rs` for Hermit and re-exported as `sys::io::is_terminal`.

## Risks
Correctness is entirely delegated to Hermit's `isatty`. Any non-standard fd interpretation in Hermit must be handled by the ABI.

## Test/Build Signals
Hermit std builds and terminal-related tests are the signals. No local tests are present.
