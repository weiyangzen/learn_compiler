# Research: sources/rust/library/std/src/os/fd/stdio.rs

## Purpose

`sources/rust/library/std/src/os/fd/stdio.rs` exposes stdio file descriptor constants for Unix-like targets.

## Important APIs and Data Structures

- Public constants: `STDIN`, `STDOUT`, and `STDERR` as `BorrowedFd<'static>` values for descriptors 0, 1, and 2.
- Unstable gates appear in this file: `unstable(feature = "stdio_fd_consts", issue = "150836")`.

## Control Flow

- The module defines transparent `BorrowedFd<'static>` constants for stdin, stdout, and stderr using raw descriptor numbers.
- Construction relies on `BorrowedFd::borrow_raw` and target libc constants, so consumers can use stdio as borrowed fd values without taking ownership.

## Dependencies

- Direct imports/re-exports include `use super::BorrowedFd`.

## Integration Points

- Underpins `std::os::fd` and the Unix/WASI/Hermit raw-fd compatibility imports.
- Connects `fs::File`, networking sockets, anonymous pipes, and stdio handles to raw and owned descriptor APIs.

## Risks

- Constants must never imply ownership or close responsibility for process stdio.
- Targets without conventional file descriptor numbers need cfg exclusions to avoid invalid assumptions.

## Test and Build Signals

- Compile tests should verify `STDIN`, `STDOUT`, and `STDERR` are available only under the intended feature/cfg.
- Runtime smoke tests can compare their raw fd values with `io::stdin/stdout/stderr` raw descriptors.
