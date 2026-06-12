# Research: sources/rust/library/std/src/sys/stdio/teeos.rs

## Purpose
Implements TeeOS output through a debug supervisor call while using unsupported stdin.

## Important APIs and Data Structures
Aliases `Stdin` to unsupported stdin, defines `Stdout`, aliases `Stderr = Stdout`, and exports `STDIN_BUF_SIZE`, `is_ebadf`, and `panic_output`. Internal `debug_call` issues `svc #99`.

## Control Flow
`Stdout::write` caps each write at 512 bytes, calls the debug command with buffer pointer and length, and returns `InvalidInput` on nonzero result. `flush` is a no-op.

## Dependencies
Depends on AArch64 inline assembly, libc `EBADF`, and unsupported stdio.

## Integration Points
Selected by `stdio/mod.rs` for TeeOS.

## Risks
Large writes are partial by design due to the debug put-bytes limit. The assembly ABI must match the TeeOS kernel call convention.

## Test and Build Signals
No local tests; target build and runtime logging tests validate behavior.
