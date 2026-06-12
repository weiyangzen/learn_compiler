# Research: sources/rust/library/std/tests/windows_unix_socket.rs

## Purpose
This Windows-only suite tests the unstable Windows Unix-domain socket API. It validates bind/connect, echo I/O, path length failure, duplicate bind failure, and OS-version gating for Windows 10 v1803 or newer.

## Important APIs/Data Structures
- `std::os::windows::net::{UnixListener, UnixStream}` are the APIs under test.
- `skip_nonapplicable_oses!` skips tests on Windows versions before RS4/v1803.
- Inline FFI bindings to `RtlVerifyVersionInfo` and `VerSetConditionMask` implement version detection using `OSVERSIONINFOEXW`.

## Control Flow
Each socket test first checks OS applicability. Smoke and echo tests create a socket path in `temp_dir`, remove stale files, bind a listener, spawn client/server threads, exchange bytes, and clean up the socket path. Error tests assert that an overly long path and duplicate bind return errors. Version helpers build a condition mask and call `RtlVerifyVersionInfo`.

## Dependencies
The file is gated to Windows and not Miri, enables `windows_unix_domain_sockets`, and uses `std::io::{Read, Write}`, `std::{mem, thread}`, filesystem cleanup, and `windows_link::link!` for FFI.

## Integration Points
It validates `std::os::windows::net` integration with Windows AF_UNIX support and kernel version APIs.

## Risks
Temp socket paths are fixed names and could collide with stale files from parallel or failed runs, though the tests remove before/after. OS-version detection must stay aligned with Windows support boundaries. Network/socket support is unavailable in Miri.

## Test/Build Signals
Passing tests on applicable Windows versions signal that Windows UDS bind/connect/read/write and error paths behave as expected.
