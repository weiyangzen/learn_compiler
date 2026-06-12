# Research: sources/rust/library/std/src/sys/fs/common.rs

## Purpose
This file provides shared filesystem helpers for targets whose native backend can reuse portable behavior. It implements generic file copying, recursive directory removal, existence checks, and a simple directory handle abstraction based on canonical paths.

## Important APIs and Data Structures
- `NOT_FILE_ERROR` is a reusable `InvalidInput` error for copy sources that are not regular files or symlinks to regular files.
- `copy(from, to)` opens the source, validates `metadata().is_file()`, copies bytes, and propagates source permissions to the destination.
- `remove_dir_all(path)` removes a symlink as a file and otherwise delegates to recursive traversal.
- `exists(path)` maps successful metadata to `true`, `NotFound` to `false`, and other errors through unchanged.
- `Dir { path: PathBuf }` supports `Dir::open` via `canonicalize` and `Dir::open_file` via path joining.

## Control Flow
`copy` opens source and destination using public `fs::File` wrappers, then uses `io::copy` and sets destination permissions after the byte copy. `remove_dir_all` first calls `symlink_metadata` to avoid traversing symlinks; recursive deletion walks `read_dir`, removes files, recurses into directories, ignores internal `NotFound` races, and finally removes the root directory through `ignore_notfound`.

## Dependencies
The module depends on `crate::fs` public wrappers, backend `File` and `OpenOptions`, `crate::sys::helpers::ignore_notfound`, `crate::io`, and path types. It intentionally avoids platform-specific syscalls.

## Integration Points
Several backend modules re-export these helpers when their platform lacks a specialized implementation. `Dir` acts as the fallback implementation for `std::fs::Dir` on targets without descriptor-relative directory open support.

## Risks
The recursive removal fallback is path-based, so it is more exposed to races than descriptor-relative implementations. `copy` sets permissions after writing, leaving a short window where destination permissions may differ. `Dir::open_file` joins paths under a canonical root but does not provide openat-style race resistance.

## Test and Build Signals
Expected signals are platform filesystem tests for `copy`, `remove_dir_all`, `exists`, and `Dir::open_file`. Build success on non-Unix backends using this module verifies that the shared API shape matches each backend's `File` and `OpenOptions` types.
