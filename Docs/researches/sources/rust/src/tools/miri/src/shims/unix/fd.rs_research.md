# Research: sources/rust/src/tools/miri/src/shims/unix/fd.rs

## Purpose
`fd.rs` implements Unix file-descriptor operations that are shared across Unix targets in Miri. It provides the interpreter-facing behavior for `dup`, `dup2`, `fcntl`, `flock`, `ioctl`, `close`, scalar reads/writes, and vectored reads/writes. It also defines the Unix-specific file-description extension points used by host files, sockets, eventfd, epoll, and other descriptor implementations.

## Important APIs and Data Structures
`FlockOp` normalizes `LOCK_SH`, `LOCK_EX`, `LOCK_NB`, and `LOCK_UN` into shared, exclusive, or unlock operations.

`UnixFileDescription` extends `FileDescription` with Unix-only hooks: `pread`, `pwrite`, `flock`, `ioctl`, and `epoll_active_events`. The default implementations report unsupported operations, so concrete descriptor types opt in only where they can model the behavior.

`EvalContextExt` exposes the descriptor syscalls to foreign-item dispatch. Its key methods are `dup`, `dup2`, `flock`, `ioctl`, `fcntl`, `close`, `read`, `write`, `readv`, and `writev`.

The private `EvalContextPrivExt` contains `read_from_fd` and `write_to_fd`, which centralize zero-length handling, optional short I/O simulation, and dispatch to either normal read/write or positioned pread/pwrite.

## Control Flow
Descriptor-number operations first look up `this.machine.fds` and return `EBADF` through Miri's libc-error helpers when the fd is absent. `dup` inserts another reference to the same file description, while `dup2` overwrites the target fd and closes the old target reference if needed.

`fcntl` decodes a limited command set: `F_GETFD`, `F_DUPFD`, `F_DUPFD_CLOEXEC`, `F_GETFL`, `F_SETFL`, and macOS `F_FULLFSYNC`. Unsupported commands abort interpretation with an unsupported-operation diagnostic. `F_SETFL` deliberately ignores access and creation flags that POSIX says are not stored by that command.

`read` and `write` validate the entire guest buffer, cap byte counts to target and host `isize`, locate the file description, and then call the private helper with an asynchronous callback that writes the return value or errno into `dest`.

`readv` allocates one temporary buffer, reads into it once, and copies initialized bytes into the guest iovecs in order. `writev` copies guest iovec bytes into one temporary buffer before issuing one write. This preserves atomic vectored-I/O semantics at Miri's abstraction level.

## Dependencies
The file depends on Miri's file-description table (`crate::shims::files`), libc constant evaluation, interpreter memory helpers, callback machinery, and random short-operation mode. It also references `EpollReadiness` so any Unix file description can report readiness to the Linux-like epoll implementation.

## Integration Points
`unix/foreign_items.rs` and target-specific foreign item dispatchers call these methods for libc symbols such as `read`, `write`, `pread`, `pwrite`, `readv`, `writev`, `close`, `fcntl`, `dup`, `dup2`, `flock`, and `ioctl`.

Concrete file descriptions integrate through `UnixFileDescription`: `fs.rs` implements positioned I/O and locks for `FileHandle`; `eventfd.rs` implements readiness; `epoll.rs` implements the epoll descriptor itself.

The helpers interact with blocking descriptors through `DynMachineCallback`, allowing calls to complete immediately or after a blocked thread resumes.

## Risks
The positioned file API is only available for descriptor types that implement `pread`/`pwrite`; other descriptors throw unsupported errors. Vectored I/O sums lengths into a temporary allocation and assumes the total fits into host `usize`, so extremely large iovec sets depend on earlier conversions and host limits. Short I/O mode intentionally adds nondeterminism, which is useful for testing but can expose latent caller assumptions. `dup2` ignores close errors per POSIX, but that means resource-release failures are intentionally hidden.

## Test and Build Signals
Relevant signals include Miri tests that exercise libc fd operations, short reads/writes, vectored I/O, `fcntl` flag behavior, and invalid-fd errno paths. Because these methods are routed through foreign item shims, build failures usually surface as missing trait imports, wrong callback lifetimes, or target libc constant mismatches.
