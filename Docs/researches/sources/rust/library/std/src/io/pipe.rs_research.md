# Research: sources/rust/library/std/src/io/pipe.rs

## Purpose

`pipe.rs` exposes anonymous OS pipes as stable `std::io` types. It provides `pipe()`, `PipeReader`, and `PipeWriter`, then forwards `Read` and `Write` trait methods to the platform implementation.

The file documents pipe blocking, EOF, sharing, interleaving, platform mapping, and capacity behavior.

## Important APIs/Data Structures

- `pub fn pipe() -> io::Result<(PipeReader, PipeWriter)>` creates a connected read/write pair.
- `PipeReader(pub(crate) imp::Pipe)` wraps the platform pipe read end.
- `PipeWriter(pub(crate) imp::Pipe)` wraps the platform pipe write end.
- `try_clone` on both endpoints duplicates the underlying file description/handle.
- `FromInner<imp::Pipe>` and `IntoInner<imp::Pipe>` bridge public wrappers and `sys::pipe`.
- `Read` is implemented for both `PipeReader` and `&PipeReader`.
- `Write` is implemented for both `PipeWriter` and `&PipeWriter`.

## Control Flow

`pipe()` delegates to `sys::pipe::pipe()` and wraps the resulting platform endpoints. `try_clone` delegates to `imp::Pipe::try_clone`.

Reader impls forward `read`, `read_vectored`, `is_read_vectored`, `read_to_end`, and `read_buf` to the inner platform pipe. Writer impls forward `write`, `write_vectored`, and `is_write_vectored`; `flush` is a no-op that returns success because an unbuffered pipe writer has no local buffer to flush.

Borrowed endpoint impls allow shared pipe handles to be used without taking ownership, which matches examples that pass cloned endpoints into child-process setup.

## Dependencies

The file depends on `crate::io` for traits and result types, and on `crate::sys::{pipe as imp, FromInner, IntoInner}` for platform-specific pipe creation, cloning, and I/O.

It uses `io::IoSlice`, `io::IoSliceMut`, and `io::BorrowedCursor` from `io/mod.rs` for vectored and uninitialized-buffer reads.

## Integration Points

`io/mod.rs` reexports `pipe`, `PipeReader`, and `PipeWriter`. Process-spawning APIs can consume these endpoint types as standard handles through platform integration outside this file.

The documentation examples show integration with `std::process::Command`, where pipe endpoints are used for child stdin/stdout/stderr. EOF behavior depends on dropping all writer copies.

## Risks

Pipe behavior is inherently platform-dependent. Capacity, blocking, clone semantics, and write interleaving are delegated to the OS and must not be over-specified.

Deadlock is a practical risk when both sides of a child process communicate through pipes and one side fills a pipe before the other is drained. The examples call this out.

`flush` being a no-op is correct for this wrapper but could surprise callers expecting it to synchronize with a reader. It only means no local userspace buffer exists.

## Test/Build Signals

`pipe/tests.rs` creates a pipe, clones both ends, writes bytes through a cloned writer, drops the original writer to allow EOF, then reads the full string through a cloned reader. This validates creation, cloneability, trait forwarding, EOF-on-writer-drop, and UTF-8 read integration.

Build signals include availability of `sys::pipe` on the target and successful stable reexport through `io/mod.rs`.
