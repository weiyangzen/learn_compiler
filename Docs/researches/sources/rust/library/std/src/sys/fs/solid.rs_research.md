# Research: sources/rust/library/std/src/sys/fs/solid.rs

## Purpose
This file implements the filesystem backend for SOLID ASP3. It translates the standard internal filesystem API to SOLID filesystem ABI calls and enforces target-specific path rules.

## Important APIs and Data Structures
- Internal `FileDesc` wraps a non-minus-one `c_int` descriptor using `NotAllOnes`.
- `File` owns a `FileDesc` and closes it in `Drop`.
- `FileAttr` stores `abi::stat`.
- `ReadDir` shares `InnerReadDir` through `Arc`; `InnerReadDir` closes the SOLID directory handle in `Drop`.
- `DirEntry` stores an `abi::dirent` plus the shared directory context.
- `OpenOptions` stores standard flags and `custom_flags`.
- `FilePermissions`, `FileType`, `FileTimes`, and `DirBuilder` implement the backend surface.

## Control Flow
The `cstr` helper rejects relative paths, wraps absolute paths with the `\TS` prefix, and rejects interior NULs. `OpenOptions` computes access and creation flags before `File::open` calls `SOLID_FS_Open`. Reads, writes, seeks, ftell, sync, chmod, mkdir, unlink, rename, stat, and directory calls are direct ABI calls with `SolidError` conversion. Recursive removal walks `readdir`, recurses into directories, unlinks files, ignores internal `NotFound`, and removes the final directory.

## Dependencies
The backend depends on `crate::sys::pal::{abi, error}`, SOLID OS string byte conversion, `MaybeUninit`, `Arc`, `ignore_notfound`, and `common::{Dir, exists}`.

## Integration Points
`fs/mod.rs` selects this backend for `target_os = "solid_asp3"`. It implements the same type and function names consumed by `std::fs` wrappers, including custom open flags through platform extension traits.

## Risks
Relative paths are deliberately unsupported, which can surprise generic filesystem tests. Symlinks, file locks, truncation, duplication, file attribute by handle, set times, set permissions by handle, and canonicalization are unsupported. Unsafe FFI relies on SOLID filling `MaybeUninit` outputs correctly. `copy` does not preserve permissions because it uses a local byte-copy implementation.

## Test and Build Signals
Build success validates ABI names, constants, and descriptor niche types. Runtime tests should cover path wrapping, absolute-path rejection behavior, directory iteration end handling, and consistent error conversion from `SolidError`.
