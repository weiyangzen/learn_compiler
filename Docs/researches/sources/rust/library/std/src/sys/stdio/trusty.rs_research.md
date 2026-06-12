# Research: sources/rust/library/std/src/sys/stdio/trusty.rs

## Purpose
Implements Trusty stdout and stderr through `writev`, while using unsupported stdin.

## Important APIs and Data Structures
Aliases `Stdin` to unsupported stdin, defines separate `Stdout` and `Stderr`, supports scalar and vectored writes, and exports `STDIN_BUF_SIZE`, `is_ebadf`, and `panic_output`.

## Control Flow
`Stdout` writes to `STDOUT_FILENO`; `Stderr` writes to `STDERR_FILENO`. `write` wraps a single buffer as one `iovec`; `write_vectored` passes the caller's slices capped to `c_int::MAX`.

## Dependencies
Depends on libc `writev`, `iovec`, standard fd constants, and unsupported stdio.

## Integration Points
Selected by `stdio/mod.rs` for Trusty.

## Risks
Single-buffer `write` treats any returned length larger than requested, including negative cast behavior, as an OS error. `is_ebadf` returns true for all errors.

## Test and Build Signals
No local tests; Trusty target builds and runtime output tests validate behavior.
