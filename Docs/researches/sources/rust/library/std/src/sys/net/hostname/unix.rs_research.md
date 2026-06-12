# Research: sources/rust/library/std/src/sys/net/hostname/unix.rs

## Purpose
Retrieves the local hostname on Unix-family targets and returns it as an `OsString` preserving raw bytes.

## Important APIs/Data Structures
The public API is `hostname() -> io::Result<OsString>`. It uses a growable `Vec<u8>` buffer, `libc::sysconf`, `libc::gethostname`, `libc::strnlen`, and `OsStringExt::from_vec`.

## Control Flow
The function queries `_SC_HOST_NAME_MAX`, defaults to 255 on failure, reserves capacity for a nul terminator, calls `gethostname`, and checks for success or resize-worthy errors. On success it uses `strnlen` to find the nul terminator and detect possible truncation; if no terminator is found, it reserves a larger buffer and retries.

## Dependencies
Depends on libc hostname APIs, `crate::sys::io::errno`, raw-byte Unix `OsString`, and fallible vector allocation.

## Integration Points
Selected by `hostname/mod.rs` for Unix-like targets except ESP-IDF, and re-exported through `sys/net/mod.rs`.

## Risks
POSIX permits silent truncation, and the code can only reliably detect truncation when the nul terminator is missing. Repeated reserve growth handles `EINVAL` and `ENAMETOOLONG` but could loop until allocation fails on unusual systems. Buffer initialization assumptions are carefully limited to bytes up to `strnlen`.

## Test/Build Signals
Runtime tests should compare with system hostname behavior, including long names where the OS reports `ENAMETOOLONG` or omits the nul terminator. Build validates Unix `OsStringExt` and libc constants.
