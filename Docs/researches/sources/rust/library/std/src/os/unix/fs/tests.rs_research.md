# Research: sources/rust/library/std/src/os/unix/fs/tests.rs

## Purpose
Tests selected Unix filesystem extension behavior: vectored positioned I/O and FIFO creation/use.

## Important APIs/Data Structures
The tests exercise `FileExt::read_vectored_at`, `FileExt::write_vectored_at`, `mkfifo`, `PermissionsExt::from_mode`, `IoSlice`, and `IoSliceMut`.

## Control Flow
Each test creates a temporary directory. Vectored read/write tests seed a file, call the extension method at a fixed offset, and allow either partial or full vectored completion. The FIFO test creates a named pipe, opens read/write ends, writes a string, drops the writer, and reads the full string back.

## Dependencies
Depends on `super::*`, `crate::test_helpers::tmpdir`, `std::fs` types, and `std::io` traits imported by the parent module.

## Integration Points
Compiled as the test module for `std::os::unix::fs`. It validates public extension behavior against actual filesystem syscalls.

## Risks
The vectored tests intentionally accept partial results, so they check correctness but not full vector completion guarantees. `mkfifo` behavior depends on platform support and permissions.

## Test/Build Signals
Passing these tests signals that positioned vectored I/O and FIFO creation are wired through correctly. Failures would point to `sys::fs` or platform syscall behavior more than to this test module.
