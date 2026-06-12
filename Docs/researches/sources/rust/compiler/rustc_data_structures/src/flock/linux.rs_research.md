# Research: sources/rust/compiler/rustc_data_structures/src/flock/linux.rs

## Purpose

`flock/linux.rs` implements `Lock` using `libc::flock` for Linux-like targets, chosen because WSL1 does not support `fcntl` advisory locks properly.

## Important APIs/Data Structures

- `Lock` owns the opened `File`; closing it releases the lock.
- `Lock::new` opens the path read/write, optionally creates it with mode `0o600`, and calls `flock`.
- `wait` controls `LOCK_NB`; `exclusive` selects `LOCK_EX` versus `LOCK_SH`.
- `error_unsupported` recognizes `ENOTSUP` and `ENOSYS`.

## Control Flow

The constructor opens the lock file, builds the `flock` operation bits, performs the unsafe system call on the raw file descriptor, and returns the `Lock` on success or the last OS error on failure. No explicit `Drop` unlock is needed because `flock` locks are tied to the file descriptor.

## Dependencies

It depends on Unix `OpenOptionsExt` for mode, `AsRawFd`, `libc::flock`, and standard `io`/`Path`.

## Integration Points

Selected by `flock.rs` for Linux and Redox; it presents the same `Lock` API as the Unix, Windows, and unsupported backends.

## Risks

`flock` semantics differ from `fcntl`, especially across fork/dup/network filesystems. The implementation assumes open read/write succeeds for both shared and exclusive locks. Nonblocking failures surface as OS errors for callers to classify.

## Test/Build Signals

Signals are Linux builds with `libc`, tests acquiring shared/exclusive locks, nonblocking contention behavior, and ensuring lock release after dropping the `Lock` file owner.
