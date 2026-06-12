# Research: sources/rust/library/std/src/sys/pal/windows/handle.rs

## Purpose

This file defines std's owned Windows `Handle` wrapper and common synchronous and overlapped I/O operations for Windows handles. It centralizes conversion between raw handles, owned handles, and std I/O traits.

## Important APIs/Data Structures

`Handle(OwnedHandle)` is the central type. It implements `AsInner`, `IntoInner`, `FromInner`, `AsHandle`, `AsRawHandle`, `IntoRawHandle`, and `FromRawHandle`. Important methods include `new_event`, `read`, `read_at`, `read_buf`, `read_overlapped`, `overlapped_result`, `cancel_io`, `write`, `write_at`, `try_clone`, `duplicate`, `synchronous_read`, and `synchronous_write`.

## Control Flow

Simple reads and writes route through NT synchronous I/O calls. The implementation clamps transfer sizes to `u32::MAX`, waits when `NtReadFile` or `NtWriteFile` returns `STATUS_PENDING`, then converts NTSTATUS values to DOS errors. Overlapped reads use `ReadFile` and return `Ok(None)` for `ERROR_IO_PENDING`.

## Dependencies

The file depends on Windows handle traits, `OwnedHandle`, `BorrowedCursor`, `IoSlice` types, Windows C APIs, `cvt`, NT status helpers, and `rtabort!` for unrecoverable async-handle misuse.

## Integration Points

`Handle` is reused by Windows file, pipe, process, and I/O modules. `sys/pipe/windows.rs` aliases `Pipe` to `Handle`, and higher-level `Read` implementations delegate through `impl Read for &Handle`.

## Risks

The largest risk is returning from a supposedly synchronous I/O operation that remains pending; the code aborts to prevent later writes into expired buffers or stack frames. Broken pipe and EOF are intentionally mapped to zero-byte reads in specific paths, so changes can affect pipe semantics.

## Test/Build Signals

Build signals are successful Windows compilation with raw-handle traits. Tests should exercise file reads and writes, pipe EOF, read-at EOF, overlapped pending/completion paths, duplicate handles, and async-handle abort behavior where testable.
