# Research: sources/rust/library/std/src/sys/fd/motor.rs

## Purpose
Implements Motor OS file descriptor operations over `moto_rt` file and network APIs.

## Important APIs/Data Structures
Defines tuple `FileDesc(OwnedFd)` with read/write, default vectored read/write, `read_buf`, `read_to_end`, `set_nonblocking`, `duplicate`, `try_clone`, and raw/owned fd trait implementations.

## Control Flow
Read/write call `moto_rt::fs::{read, write}` and map errors through `map_motor_error`. Vectored methods use default std helpers, so `is_read_vectored` and `is_write_vectored` return false. Duplicating calls `moto_rt::fs::duplicate` and wraps the returned raw fd.

## Dependencies
Depends on `moto_rt::fs`, `moto_rt::net`, fd traits, `map_motor_error`, `BorrowedCursor`, and I/O slice helpers.

## Integration Points
Selected by `fd/mod.rs` for Motor. It supports Motor file and socket-like nonblocking behavior through the runtime.

## Risks
Vectored I/O is emulated, not native. Nonblocking is delegated through network runtime calls even though the wrapper is fd-generic. Correct raw fd ownership depends on `OwnedFd` conversions.

## Test/Build Signals
Runtime tests should cover read/write, duplication, nonblocking toggles, error mapping, and default vectored behavior.
