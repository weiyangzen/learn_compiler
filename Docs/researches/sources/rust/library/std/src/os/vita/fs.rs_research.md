# Research: sources/rust/library/std/src/os/vita/fs.rs

## Purpose
This file exposes PlayStation Vita metadata fields through a platform-specific `MetadataExt` trait for `std::fs::Metadata`.

## Important APIs/Data Structures
`MetadataExt` provides POSIX-like stat accessors: `st_dev`, `st_ino`, `st_mode`, `st_nlink`, `st_uid`, `st_gid`, `st_rdev`, `st_size`, `st_atime`, `st_atime_nsec`, `st_mtime`, `st_mtime_nsec`, `st_ctime`, `st_ctime_nsec`, `st_blksize`, and `st_blocks`.

## Control Flow
Each method is a direct accessor into `Metadata` internals via `self.as_inner().as_inner()`, casting libc/stat fields into stable return types. Nanosecond accessors return `0`, reflecting unavailable subsecond fields in this target representation.

## Dependencies
It depends on `crate::fs::Metadata`, `crate::sys::AsInner`, and the Vita sys metadata layout.

## Integration Points
The module is exported from `std::os::vita::fs` and mirrors Unix-style metadata extension APIs for target-specific Vita code.

## Risks
The trait exposes raw stat layout assumptions. If the Vita libc/stat representation changes, these casts can become stale. Nanosecond accessors intentionally report zero, which can surprise code expecting precision.

## Test/Build Signals
Useful signals are Vita target builds and metadata extension compile tests. Runtime validation requires a Vita-capable environment because these methods depend on target filesystem stat data.
