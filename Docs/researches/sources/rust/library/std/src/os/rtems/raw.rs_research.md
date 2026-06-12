# Research: sources/rust/library/std/src/os/rtems/raw.rs

## Purpose
Provides deprecated RTEMS raw OS type aliases for historical `std::os::*::raw` compatibility.

## Important APIs/Data Structures
The file defines aliases such as `pthread_t`, `blkcnt_t`, `blksize_t`, `dev_t`, `ino_t`, `mode_t`, `nlink_t`, `off_t`, and `time_t`, all mapped directly to `libc` types.

## Control Flow
No runtime control flow exists. The file only contributes type definitions and crate attributes.

## Dependencies
Depends on the `libc` crate/platform bindings for the exact RTEMS raw type definitions.

## Integration Points
Used internally by `std::os::rtems` and compatibility code that still references raw aliases. The module is deprecated in favor of using the external `libc` crate.

## Risks
The main risk is ABI drift if `libc` definitions change or the target has variant RTEMS layouts. Since these are aliases, any mismatch propagates directly into FFI-facing code.

## Test/Build Signals
Build success for RTEMS confirms the aliases resolve. The deprecation and stability attributes are part of rustdoc/API compatibility signals; no local tests are present.
