# Research: sources/rust/library/std/src/sys/random/apple.rs

## Purpose
Provides random bytes on Apple platforms through `CCRandomGenerateBytes`.

## Important APIs and Data Structures
The only exported API is `fill_bytes(&mut [u8])`.

## Control Flow
`fill_bytes` passes the destination pointer and length to `libc::CCRandomGenerateBytes` and asserts `kCCSuccess`.

## Dependencies
Depends on Apple libc CommonCrypto symbols exposed through libSystem.

## Integration Points
Selected by `random/mod.rs` for `target_vendor = "apple"` and used by default random sources and HashMap key generation through the shared fallback.

## Risks
Failure is handled by assertion/panic. The file intentionally avoids `Security.framework` linkage and uses an App Store-compatible API.

## Test and Build Signals
Build cfg and Apple platform tests are the main signals; no local tests are included.
