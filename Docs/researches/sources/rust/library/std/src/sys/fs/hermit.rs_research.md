# Research: sources/rust/library/std/src/sys/fs/hermit.rs

## Purpose
This file implements the `std::sys::fs` backend for Hermit. It maps the standard filesystem abstraction onto `hermit_abi` calls and a Unix-like `FileDesc`, while marking unsupported operations explicitly.

## Important APIs and Data Structures
- `File(FileDesc)` wraps a Hermit file descriptor.
- `FileAttr` stores a Hermit `stat` structure.
- `ReadDir` owns an `Arc<InnerReadDir>` containing the root path and a byte buffer of `dirent64` records.
- `DirEntry` stores root, inode, type, and name.
- `OpenOptions` stores read/write/append/truncate/create/create_new flags plus a creation `mode`.
- `FilePermissions`, `FileType`, `FileTimes`, and `DirBuilder` provide the standard backend surface.

## Control Flow
Open option methods set booleans, and `get_access_mode`/`get_creation_mode` translate them into Hermit flags. `File::open` converts a Rust path to a C string and calls `hermit_abi::open`, wrapping the result in `FileDesc`. Directory reading opens the directory, repeatedly calls `getdents64` into a growing buffer until it fits, and then `ReadDir::next` parses records by `d_reclen`. Metadata calls populate `stat` using `stat`, `lstat`, or `fstat`.

## Dependencies
The backend depends on `crate::os::hermit::hermit_abi`, Hermit OS string conversions, `FileDesc`, `run_path_with_cstr`, `SystemTime`, and conversion traits such as `AsInner` and `FromRawFd`. It reuses `common::{Dir, copy, exists}`.

## Integration Points
`fs/mod.rs` selects this module for `target_os = "hermit"` and re-exports its `File`, metadata, directory, permission, and builder types. The backend integrates with raw fd APIs through `AsFd`, `AsRawFd`, `IntoRawFd`, and `FromRawFd`.

## Risks
Several operations return `unsupported` or raw OS error 22, including `fsync`, truncation, duplication, permissions, times, rename, links, canonicalize, and recursive removal. `FilePermissions::set_readonly` is unimplemented. Directory parsing relies on Hermit's `dirent64` layout and a 1 MB buffer cap. Incorrect `d_reclen` handling or malformed directory buffers would be unsafe.

## Test and Build Signals
Build signals include correct Hermit ABI constants and struct layouts. Runtime signals are successful open/read/write/seek/stat/readdir/mkdir/unlink/rmdir behavior. Unsupported operations should surface stable errors rather than panics, except the currently unimplemented readonly setter.
