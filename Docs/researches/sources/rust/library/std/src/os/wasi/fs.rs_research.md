# Research: sources/rust/library/std/src/os/wasi/fs.rs

## Purpose
This file defines WASI-specific filesystem extension traits and p1 syscall wrappers for `std::fs` types.

## Important APIs/Data Structures
`FileExt` adds cursor-independent `read_at`, vectored reads, `read_buf_at`, `read_exact_at`, `write_at`, vectored writes, and `write_all_at`. On `target_env = "p1"` it also exposes fd flag/rights updates, `fd_advise`, `fd_allocate`, directory creation/removal, and file unlinking. `OpenOptionsExt` adds `custom_flags`. `MetadataExt`, `FileTypeExt`, and `DirEntryExt` expose WASI stat and file-type fields. Free functions wrap p1 `path_link`, `path_rename`, `path_symlink`, and portable `symlink_path`.

## Control Flow
Common read/write methods delegate to `File` internals via `AsInner`; exact/all helpers loop over short reads or writes and ignore interrupted errors. p1-only methods convert raw fds with `AsRawFd`, convert paths to UTF-8, call `wasip1` functions, and map errno through `err2io`.

## Dependencies
It depends on `crate::fs`, `crate::io`, `crate::sys::{AsInner, AsInnerMut}`, `wasip1`, `libc` file-type constants, and target cfg `p1`.

## Integration Points
This is the main `std::os::wasi::fs` extension layer, re-exported by the WASI prelude and used by code needing descriptor-relative filesystem operations.

## Risks
p1 path syscalls require UTF-8 paths; invalid `OsStr` values become errors. Rights and flag manipulation can remove capabilities needed by later operations. Short I/O helper loops must handle offset arithmetic correctly.

## Test/Build Signals
WASI p1 builds should exercise syscall wrappers; p2 builds should ensure p1-only items are hidden. File I/O tests should cover short reads/writes, invalid advice values, and UTF-8 path rejection.
