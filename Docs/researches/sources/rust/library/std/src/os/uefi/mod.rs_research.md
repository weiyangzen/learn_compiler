# Research: sources/rust/library/std/src/os/uefi/mod.rs

## Purpose
Declares platform-specific `std::os::uefi` extensions.

## Important APIs/Data Structures
The module exports `env` and maps `ffi` to the Windows FFI implementation via `#[path = "../windows/ffi.rs"]`.

## Control Flow
There is no runtime control flow in this declaration file.

## Dependencies
Depends on sibling `env.rs` and reused Windows FFI source. It is gated by unstable `uefi_std` and documented for `target_os = "uefi"`.

## Integration Points
This is the UEFI platform root under `std::os`, providing both environment pointer access and OS string/FFI compatibility through the reused FFI module.

## Risks
Reusing Windows FFI assumes UEFI string/FFI conventions match the Windows implementation sufficiently. Module visibility changes would affect the unstable UEFI API surface.

## Test/Build Signals
UEFI target compilation and rustdoc cfg/stability checks are the direct signals. No direct tests are present in this file.
