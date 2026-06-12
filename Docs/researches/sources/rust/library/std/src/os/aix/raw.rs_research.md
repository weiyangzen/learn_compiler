# Research: sources/rust/library/std/src/os/aix/raw.rs

## Purpose

This file exposes AIX-specific raw type definitions through `std::os::aix::raw`. It provides stable aliases to libc types for ABI-oriented code.

## Important APIs and Data Structures

- Re-exported `pthread_t` is stable under feature `pthread_t`.
- Re-exported raw types include `blkcnt_t`, `blksize_t`, `dev_t`, `ino_t`, `mode_t`, `nlink_t`, `off_t`, `stat`, and `time_t`.
- All raw definitions are sourced from `libc`.

## Control Flow

There is no runtime control flow. The module is a set of public re-exports with stability annotations.

## Dependencies

The file depends on the `libc` crate's AIX definitions matching the platform ABI. It is part of the AIX OS-specific module tree.

## Integration Points

Users that still rely on `std::os::aix::raw` can refer to C-compatible types while interacting with platform APIs. The module also aligns with the sibling `fs` module, whose metadata accessors expose fields compatible with these raw types.

## Risks

- ABI correctness is entirely tied to `libc` definitions.
- Raw type aliases are compatibility surface; changing them can break FFI code.
- The module exposes low-level platform details and should not be treated as portable across Unix targets.

## Test and Build Signals

Successful AIX target compilation verifies that all `libc` names resolve. ABI tests or bindgen comparison on AIX would provide stronger validation. Rustdoc/API tests should confirm the public aliases remain available.
