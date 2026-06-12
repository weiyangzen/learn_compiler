# Research: sources/rust/library/std/src/os/vxworks/fs.rs

## Purpose
This file provides VxWorks-specific access to raw metadata/stat fields through `MetadataExt`.

## Important APIs/Data Structures
`MetadataExt` exposes device, inode, mode, link count, uid/gid, rdev, size, atime/mtime/ctime seconds and nanoseconds, block size, block count, and `st_attrib`. The implementation adapts time fields for `vxworks_lt_25_09` versus newer VxWorks layouts.

## Control Flow
Each accessor reads `Metadata` internals with `AsInner` and casts the corresponding stat field. Conditional compilation switches between legacy second-only fields with zero nanoseconds and newer `st_atim`, `st_mtim`, and `st_ctim` timespec fields.

## Dependencies
It depends on `crate::fs::Metadata`, `crate::sys::AsInner`, target cfg `vxworks_lt_25_09`, and the VxWorks sys metadata struct.

## Integration Points
Exported through `std::os::vxworks::fs`, it lets VxWorks-specific applications inspect native stat metadata beyond portable `std::fs::Metadata`.

## Risks
The trait is coupled to VxWorks stat layout differences. Incorrect cfg selection can produce compile failures or wrong timestamp precision. `st_attrib` is target-specific and not portable.

## Test/Build Signals
Builds must cover both older and newer VxWorks cfgs if possible. Runtime metadata tests should verify timestamp seconds/nanoseconds and attribute field behavior on a VxWorks filesystem.
