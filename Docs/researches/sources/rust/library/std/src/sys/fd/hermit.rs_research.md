# Research: sources/rust/library/std/src/sys/fd/hermit.rs

## Purpose
Implements Hermit file descriptor operations over `hermit_abi` and Rust owned/borrowed fd traits.

## Important APIs/Data Structures
Defines `FileDesc { fd: OwnedFd }`, `max_iov`, methods for read, `read_buf`, vectored read/write, `read_to_end`, write, seek/tell, duplicate stubs, nonblocking/cloexec stubs, and `fstat`. It implements `Read for &FileDesc` plus `AsFd`, `AsRawFd`, `IntoRawFd`, `FromRawFd`, and inner conversion traits.

## Control Flow
Read/write operations call Hermit ABI syscalls and convert results through `cvt`. Vectored I/O caps slices at `IOV_MAX`. Seek maps Rust `SeekFrom` to Hermit `SEEK_*`. Unsupported operations return `unsupported()`.

## Dependencies
Depends on `hermit_abi`, Hermit fd traits, `cvt`, `unsupported`, `IoSlice`, `IoSliceMut`, `BorrowedCursor`, and `Read`.

## Integration Points
Selected by `fd/mod.rs` for Hermit. Higher-level file and stream code use this wrapper for descriptor ownership and I/O.

## Risks
Duplicate, cloexec, and nonblocking support are missing. Vectored casts assume ABI iovec layout compatibility. Seek casts large start offsets to signed values as documented.

## Test/Build Signals
Runtime tests should cover syscall error conversion, vectored I/O limits, seek/tell, and unsupported operation errors on Hermit.
