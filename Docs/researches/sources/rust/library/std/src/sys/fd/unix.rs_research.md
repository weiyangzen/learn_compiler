# Research: sources/rust/library/std/src/sys/fd/unix.rs

## Purpose
This file implements the Unix `FileDesc` wrapper used by `std` internals for low-level file-descriptor I/O. It owns an `OwnedFd`, exposes raw and borrowed descriptor conversions, and maps Rust I/O operations to libc syscalls while preserving platform-specific limits and fallbacks.

## Important APIs and Data Structures
- `FileDesc(OwnedFd)` is the core descriptor type.
- `READ_LIMIT` caps read and write buffer sizes to `c_int::MAX` on Apple targets and `ssize_t::MAX` elsewhere.
- `max_iov()` selects platform I/O vector limits from `IOV_MAX`, `UIO_MAXIOV`, or POSIX minimum fallback.
- Main methods include `read`, `read_vectored`, `read_to_end`, `read_at`, `read_buf`, `read_buf_at`, `read_vectored_at`, `write`, `write_vectored`, `write_at`, `write_vectored_at`, `set_cloexec`, `set_nonblocking`, `duplicate`, and `try_clone`.
- Trait implementations connect `FileDesc` to `Read`, `AsInner`, `IntoInner`, `FromInner`, `AsFd`, `AsRawFd`, `IntoRawFd`, and `FromRawFd`.

## Control Flow
Read and write paths call the corresponding libc syscall, wrap return values through `cvt`, and convert byte counts to `usize`. Vectored paths cap the slice count before calling `readv`, `writev`, `preadv`, or `pwritev`; targets without native vectored support use default scalar loops. Offset operations call `pread64`/`pwrite64` or their platform aliases. Android and Apple vectored-at support uses weak linkage or direct syscalls where libc symbols may be absent.

## Dependencies
The file depends on `libc`, `crate::io` cursor and vectored buffer types, `crate::os::fd` descriptor traits, weak syscall helpers for Android/Apple conditional support, and `crate::sys::cvt` for errno conversion. It also relies on cfg target matrices for libc symbol names and ABI details.

## Integration Points
`FileDesc` is embedded by higher-level filesystem backends such as Unix, Hermit, and Motor `File` implementations. The descriptor conversion traits allow platform `File` types and public fd APIs to share ownership, borrow, or expose raw file descriptors. The `Read for &FileDesc` implementation lets `read_to_end` delegate to standard buffered reading logic.

## Risks
The main risks are cfg drift across Unix-like targets, ABI differences for 64-bit offsets, and incorrect syscall availability assumptions on old Android or Apple releases. Buffer initialization safety depends on advancing `BorrowedCursor` only by successful syscall byte counts. `set_cloexec` and `set_nonblocking` must preserve existing flags, and `READ_LIMIT` must stay aligned with platform syscall constraints.

## Test and Build Signals
The companion `unix/tests.rs` file checks that `write_vectored` accepts more slices than the platform limit by internally capping the count. Build coverage is primarily cfg-driven: each target must resolve the correct libc imports and method bodies. Runtime signals include successful descriptor duplication, short reads/writes, vectored fallback behavior, and correct errno conversion through `cvt`.
