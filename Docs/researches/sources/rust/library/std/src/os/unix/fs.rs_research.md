# Research: sources/rust/library/std/src/os/unix/fs.rs

## Purpose
Provides Unix-specific filesystem extension APIs for files, permissions, open options, metadata, file types, directory entries, symbolic links, ownership changes, chroot, and FIFO creation.

## Important APIs/Data Structures
Key traits are `FileExt`, `PermissionsExt`, `OpenOptionsExt`, `MetadataExt`, `FileTypeExt`, `DirEntryExt`, `DirEntryExt2`, and `DirBuilderExt`. Free functions include `symlink`, `chown`, `fchown`, `lchown`, `chroot`, and unstable `mkfifo`.

## Control Flow
Positioned read/write methods delegate to internal file operations; exact/all variants loop until buffers are filled or written, retrying interrupted operations and reporting EOF errors when progress stops. Metadata methods proxy through platform metadata accessors. File type checks compare mode bits against libc constants. Ownership and filesystem creation functions delegate to `sys::fs`.

## Dependencies
Depends on `crate::fs`, `crate::io`, `crate::path::Path`, Unix fd traits, `crate::sys::{AsInner, AsInnerMut, FromInner}`, platform `MetadataExt`, and `libc` constants.

## Integration Points
This is the central `std::os::unix::fs` public extension layer. It bridges stable Rust filesystem types to Unix syscalls implemented in `sys::fs`, and is commonly imported through `std::os::unix::prelude`.

## Risks
Positioned writes can be affected by platform `pwrite` behavior with `O_APPEND`. `chown` and related functions use `u32::MAX` as the sentinel for unchanged uid/gid. `DirEntryExt2` exposes borrowed filename internals and must preserve lifetime safety. `mkfifo` is unstable and depends on platform support.

## Test/Build Signals
Sibling tests cover vectored positioned read/write and `mkfifo`. Broader signals include Unix filesystem test suites, target-specific cfgs such as `chroot` excluding Fuchsia, and stability gates for unstable APIs.
