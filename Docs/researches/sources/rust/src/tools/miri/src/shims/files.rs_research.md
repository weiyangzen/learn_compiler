# Research: sources/rust/src/tools/miri/src/shims/files.rs

## Purpose
This file defines Miri's generic file-description abstraction and descriptor table. It models stdin, stdout, stderr, regular host files, and a null output sink, then exposes helper methods for moving bytes between interpreted memory and host `Read`/`Write` objects.

## Important APIs/Data Structures
`FdId` is a never-reused identity for an open file description, shared across duplicated descriptors. `FileDescriptionRef<T>` and `WeakFileDescriptionRef<T>` wrap `Rc`/`Weak` references while preserving that identity. `FileDescription` is the core trait for read, write, seek, close, metadata, tty, Unix-specific, and `fcntl` operations. `FileHandle` wraps `std::fs::File` with a writability flag. `NullOutput` accepts writes without touching the host. `FdTable` maps integer file descriptors to dynamic file-description references.

## Control Flow
`FdTable::init` installs descriptors 0, 1, and 2, optionally replacing stdout/stderr with `NullOutput`. Insertion chooses the lowest available descriptor, optionally above a minimum. Closing is mediated by `FileDescriptionExt::close_ref`, which only calls `destroy` when the last duplicate reference is closed and also removes epoll interests for that `FdId`. Reads and writes call descriptor-specific methods, then use callbacks to finish potentially asynchronous machine operations.

## Dependencies
The module depends on `std::fs`, `std::io`, `Rc`/`Weak`, Miri memory helpers, `IoError`, `DynMachineCallback`, and Unix shim traits through `UnixFileDescription`.

## Integration Points
Unix and Windows syscall shims use `FdTable` for descriptor lookup. Epoll state observes `FdId` lifetimes. `read_from_host` and `write_to_host` are shared by concrete descriptor implementations and enforce provenance stripping when host bytes are consumed.

## Risks
Host interaction is intentionally blocked under isolation for stdin and files, while stdout/stderr remain writable. Regular files rely on host behavior and may return host-specific errors. Short file operations are enabled for file-backed descriptors, introducing nondeterministic coverage behavior. `FileHandle::destroy` syncs writable files to surface close-time errors but skips sync for read-only files.

## Test/Build Signals
Compile coverage requires Unix and non-Unix users to satisfy the trait surface. Behavioral tests should cover descriptor duplication, close of last versus non-last references, isolation failures, muted stdio, unwritable file writes, metadata, tty checks, and descriptor allocation gaps.
