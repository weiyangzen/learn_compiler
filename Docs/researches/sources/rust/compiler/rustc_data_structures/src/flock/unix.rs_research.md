# Research: sources/rust/compiler/rustc_data_structures/src/flock/unix.rs

## Purpose

`flock/unix.rs` implements portable Unix advisory locks with `fcntl` record locking.

## Important APIs/Data Structures

- `Lock` owns a `File` and has a custom `Drop` that unlocks with `F_UNLCK`.
- `Lock::new` opens the path read/write, optionally creates it with `S_IRWXU`, and calls `fcntl` with `F_SETLK` or `F_SETLKW`.
- `exclusive` selects `F_WRLCK` versus `F_RDLCK`.
- Hurd/x86 uses `c_int` fields where other Unix targets use `c_short`.
- `error_unsupported` recognizes `ENOTSUP` and `ENOSYS`.

## Control Flow

Construction initializes a zeroed `libc::flock`, fills type, whence, start, and length for a whole-file lock, chooses blocking or nonblocking command, and calls `fcntl`. Drop creates a matching unlock request and calls `fcntl(F_SETLK)` on the raw descriptor.

## Dependencies

It depends on `libc`, Unix file descriptor traits, `OpenOptionsExt`, and standard `io`, `mem`, and `Path`.

## Integration Points

Selected by `flock.rs` for Unix targets other than Linux/Redox. It implements the same `Lock` API expected by callers.

## Risks

`fcntl` locks are process-associated and have semantics that can surprise code using duplicated descriptors. Unlock errors in `Drop` are ignored. The Hurd-specific field-type cfg must stay correct for that target ABI.

## Test/Build Signals

Signals include Unix target builds, contention tests for blocking and nonblocking locks, unlock-on-drop tests, and Hurd/x86 cross-checking for struct field type compatibility.
