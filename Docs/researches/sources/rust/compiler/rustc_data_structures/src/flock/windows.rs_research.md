# Research: sources/rust/compiler/rustc_data_structures/src/flock/windows.rs

## Purpose

`flock/windows.rs` implements file locking using Windows `LockFileEx` over a whole-file byte range.

## Important APIs/Data Structures

- `Lock` owns the opened `File`; closing it releases the lock.
- `Lock::new` asserts the parent directory exists, opens the file with read access and broad share flags, optionally creates/writes it, and calls `LockFileEx`.
- `wait` controls `LOCKFILE_FAIL_IMMEDIATELY`; `exclusive` controls `LOCKFILE_EXCLUSIVE_LOCK`.
- `error_unsupported` recognizes `ERROR_INVALID_FUNCTION`.

## Control Flow

The constructor builds Windows-specific open options with delete/read/write sharing, opens or creates the file, builds lock flags, initializes an `OVERLAPPED`, and locks `u32::MAX` by `u32::MAX` bytes from the start. Windows API errors are converted into `io::Error` values.

## Dependencies

It depends on `std::os::windows` traits, `tracing`, and the `windows` crate modules declared in `Cargo.toml`.

## Integration Points

Selected by `flock.rs` on Windows while preserving the cross-platform `Lock` API.

## Risks

The parent-directory assertion panics rather than returning an error. The lock range is a practical whole-file convention, not tied to actual file length. Unlock is implicit on file close, so leaked `Lock` values keep locks held.

## Test/Build Signals

Signals include Windows builds, lock acquisition under shared/exclusive modes, nonblocking contention behavior, and unsupported-error classification on filesystems that do not implement locking.
