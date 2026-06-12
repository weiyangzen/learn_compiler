# Research: sources/rust/library/std/src/sys/fs/unix/dir.rs

## Purpose
This file implements descriptor-backed `std::fs::Dir` support for Unix-like targets with `openat` support. It allows opening directories and files relative to an already-open directory file descriptor.

## Important APIs and Data Structures
- `Dir(OwnedFd)` owns an open directory descriptor.
- `Dir::open` converts a `Path` to a C string and calls `open_with_c`.
- `Dir::open_file` opens a relative path with `openat64`.
- `open_with_c` applies `O_CLOEXEC`, `O_DIRECTORY`, access and creation modes, custom flags, and mode bits.
- Unstable trait implementations expose `AsRawFd`, `IntoRawFd`, `FromRawFd`, `AsFd`, and conversions to and from `OwnedFd` for public `fs::Dir`.

## Control Flow
The open path computes flags from `OpenOptions`, calls `open64`, wraps the fd in `OwnedFd`, and returns `Dir`. Opening a file relative to a directory computes similar flags without `O_DIRECTORY`, then calls `openat64` using the directory's raw fd and wraps the result as a Unix backend `File`.

## Dependencies
The module depends on libc `open64`/`openat64` or aliases, `OwnedFd`, raw fd traits, `run_path_with_cstr`, `FileDesc`, Unix backend `File`, and `OpenOptions` flag helpers.

## Integration Points
`unix.rs` includes this module on targets where descriptor-relative directory support is enabled. The resulting `Dir` type is re-exported through `fs/mod.rs` and underpins unstable `dirfd` APIs and relative file opening.

## Risks
The target cfg must choose the correct `open64` and `openat64` symbols. `open_file` assumes the provided path is meaningful relative to the directory fd after C-string conversion. Flag masking must preserve custom non-access flags while preventing conflicting access bits.

## Test and Build Signals
Build success validates the unstable public trait implementations and platform fd imports. Runtime tests should verify directory opening, relative file open behavior, close-on-exec flag application, and correct raw fd ownership transfer.
