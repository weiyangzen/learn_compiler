# Research: sources/rust/library/std/src/sys/net/hostname/windows.rs

## Purpose
Retrieves the local hostname on supported Windows targets using the wide-character Winsock API.

## Important APIs/Data Structures
The public API is `hostname() -> Result<OsString>`. It initializes Winsock, uses a `[MaybeUninit<u16>; 256]` buffer, calls `GetHostNameW`, computes length with `lstrlenW`, and constructs an `OsString` with `OsStringExt::from_wide`.

## Control Flow
`winsock::startup` is called first. The fixed-size buffer is passed to `GetHostNameW`; success is converted through `cvt`. The nul-terminated length is found without requiring bytes after the nul to be initialized, then the initialized slice is converted to a Windows `OsString`.

## Dependencies
Depends on Windows PAL C bindings, Winsock startup/error conversion, Windows `OsStringExt`, and `MaybeUninit`.

## Integration Points
Selected by `hostname/mod.rs` for Windows targets except Win7 vendor targets. Re-exported through `sys/net/mod.rs`.

## Risks
The implementation relies on Windows documentation that 256 UTF-16 code units are sufficient. Calling `winsock::startup` is required before `GetHostNameW`. The module is not selected for Win7 because the function is unavailable there.

## Test/Build Signals
Windows target builds validate API availability. Runtime tests should cover successful hostname retrieval, valid UTF-16 conversion, and Winsock initialization ordering.
