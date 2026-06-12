# Research: sources/rust/library/std/src/os/vxworks/raw.rs

## Purpose
This file defines VxWorks raw type aliases for platform-specific code.

## Important APIs/Data Structures
`pthread_t` is aliased to `crate::os::raw::c_ulong`. The module re-exports libc `blkcnt_t`, `blksize_t`, `dev_t`, `ino_t`, `mode_t`, `nlink_t`, `off_t`, and `time_t`.

## Control Flow
There is no runtime behavior. All work is compile-time type aliasing and re-export.

## Dependencies
It depends on `crate::os::raw::c_ulong` and VxWorks libc type definitions.

## Integration Points
The module supports `std::os::vxworks::raw` consumers and Unix-like thread/raw metadata code that needs VxWorks ABI spellings.

## Risks
Raw aliases are inherently ABI-sensitive. If `pthread_t` changes in the target C environment, the fixed `c_ulong` alias must be updated.

## Test/Build Signals
VxWorks target builds are the primary signal. ABI layout tests would need to compare these aliases against the platform C headers.
