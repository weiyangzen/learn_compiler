# Research: sources/rust/library/std/src/sys/process/unix/unsupported/wait_status/tests.rs

## Purpose
Validates the unsupported backend's emulated wait-status decoder by comparing it with the real Linux implementation.

## Important APIs and Data Structures
Uses `Emulated::from(wstatus)` from the local module and `Real::from_raw(wstatus)` from `std::os::unix::process::ExitStatusExt`.

## Control Flow
On Linux, `compare_with_linux` iterates raw wait statuses from `-0xf_ffff` through `0xf_ffff`. For each status it compares `code`, `signal`, `core_dumped`, `stopped_signal`, `continued`, and `into_raw`.

## Dependencies
Depends on Linux test execution, public Unix process extension traits, and the emulated `ExitStatus`.

## Integration Points
This file is included both by the unsupported wait-status module and, on Linux tests, through `unix.rs` as `unsupported_wait_status`.

## Risks
The range is large and assumes Linux is the proxy for the traditional Unix encoding. It does not validate display formatting.

## Test and Build Signals
Passing on Linux strongly indicates the emulation matches the real standard library Unix wait-status behavior for public accessors.
