# Research: sources/rust/library/std/src/os/xous/ffi/definitions.rs

## Purpose
This file defines Xous syscall numbers, syscall result tags, kernel error codes, connection/server address types, thread IDs, and process limit selectors.

## Important APIs/Data Structures
`Syscall` enumerates kernel call numbers. `SyscallResult` enumerates result tags. `Error` maps numeric kernel errors to Rust error values and implements `Display`, `Debug`, and `Error`. `InvokeType` describes message kinds. `Connection`, `ServerAddress`, `ThreadId`, and `Limits` wrap raw protocol values.

## Control Flow
Conversions map integers into typed wrappers or error enums. `ServerAddress::try_from(&str)` validates length 1..=16, zero-pads to 16 bytes, and packs little-endian `u32` words for the kernel address.

## Dependencies
It depends on `memoryflags.rs`, core conversion traits, and `crate::error::Error`.

## Integration Points
`ffi.rs` imports these definitions to construct syscall register values and decode results. Service modules rely on `Connection` and server-address conversion.

## Risks
Numeric enum values must match the Xous kernel ABI exactly. A typo or stale value will route syscalls incorrectly. The display string for `ServerNotFound` contains a spelling issue, but this is cosmetic unless tests assert exact messages.

## Test/Build Signals
ABI tests should compare enum discriminants against Xous kernel headers. Unit tests can validate server address packing, invalid lengths, and error conversion fallbacks.
