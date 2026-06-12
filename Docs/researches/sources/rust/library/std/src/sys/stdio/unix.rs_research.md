# Research: sources/rust/library/std/src/sys/stdio/unix.rs

## Purpose
Implements stdio for Unix-family, Hermit, and WASI targets using raw standard file descriptors.

## Important APIs and Data Structures
Defines `Stdin`, `Stdout`, `Stderr`, `STDIN_BUF_SIZE`, `is_ebadf`, and `panic_output`.

## Control Flow
Each read/write method temporarily wraps `STDIN_FILENO`, `STDOUT_FILENO`, or `STDERR_FILENO` in a `ManuallyDrop<FileDesc>` and delegates scalar, buffered, or vectored I/O. Flush for stdout/stderr is a no-op. Panic output uses stderr.

## Dependencies
Depends on libc or Hermit fd constants and `FileDesc`.

## Integration Points
Selected by `stdio/mod.rs` for Unix, Hermit, and WASI. Higher-level `std::io` buffering uses `STDIN_BUF_SIZE`.

## Risks
The `ManuallyDrop` wrapper is essential to avoid closing standard fds. `is_ebadf` relies on target EBADF constants.

## Test and Build Signals
No local tests; broad Unix stdio and io trait tests exercise this backend.
