# Research: sources/rust/library/std/src/os/unix/io/tests.rs

## Purpose
Tests debug formatting for Unix borrowed file descriptors.

## Important APIs/Data Structures
The test imports `AsFd` and uses `crate::fs::File` to borrow an fd.

## Control Flow
The test opens the current directory, formats `file.as_fd()` with `Debug`, and asserts that the output contains `BorrowedFd`.

## Dependencies
Depends on `crate::fs::File` and `std::os::unix::io::AsFd`.

## Integration Points
Compiled as the local test module for `std::os::unix::io`.

## Risks
The test is intentionally shallow: it verifies type identity in debug output, not fd validity or ownership semantics.

## Test/Build Signals
Passing confirms `AsFd` is implemented for `File` and the `BorrowedFd` debug representation remains recognizable.
