# Research: sources/rust/library/std/src/sys/fs/motor.rs

## Purpose
This file implements the filesystem backend for Motor OS using the `moto_rt::fs` runtime API. It presents the standard internal `std::sys::fs` API while relying on Motor file descriptors and runtime error mapping.

## Important APIs and Data Structures
- `File(FileDesc)` wraps a Motor runtime descriptor.
- `FileType` stores a Motor runtime file type byte.
- `FilePermissions` stores Motor permission bits and supports readonly toggling.
- `FileTimes` stores accessed and modified times as `u128` values.
- `FileAttr` wraps `moto_rt::fs::FileAttr`.
- `OpenOptions` stores Motor open flags in `rt_open_options`.
- `ReadDir` owns a Motor directory fd and parent path string; `DirEntry` stores runtime entry data.

## Control Flow
`OpenOptions` toggles Motor open bits as options are set. `File::open` converts `Path` to UTF-8 with `to_str`, calls `moto_rt::fs::open`, maps errors through `map_motor_error`, and wraps the fd. File I/O delegates to `moto_rt::fs` read/write/seek/flush/truncate/duplicate/stat calls. Directory iteration calls `opendir`, `readdir`, and `closedir`, converting each runtime directory entry into `DirEntry`.

## Dependencies
The backend depends on `moto_rt::fs`, `crate::sys::map_motor_error`, `FileDesc`, `SystemTime` conversion helpers, path types, and fd conversion traits. It reuses `common::{Dir, exists}`.

## Integration Points
`fs/mod.rs` selects this backend on `target_os = "motor"`. It supports raw fd integration through `AsFd`, `AsRawFd`, `IntoRawFd`, and `FromRawFd`, allowing public file handles to participate in fd-based APIs.

## Risks
Paths must be valid UTF-8; non-UTF-8 paths return `InvalidFilename`. Symlinks, hard links, file times, and locking are unsupported. `ReadDir::drop` unwraps `closedir`, so close failures would panic. `DirEntry::filename` unwraps UTF-8 conversion from raw runtime bytes.

## Test and Build Signals
Build requires the Motor runtime APIs and constants to match. Runtime signals include correct error mapping for path conversion, open flags, directory iteration, and metadata timestamps. Tests should cover unsupported operations returning `Unsupported`, not accidental success or panics.
