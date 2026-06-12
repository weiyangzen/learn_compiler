# Research: sources/rust/library/std/src/os/windows/fs.rs

## Purpose
This file defines Windows-specific filesystem extensions for random-access file I/O, `OpenOptions`, permissions, metadata, file types, file times, symlinks, and junction points.

## Important APIs/Data Structures
`FileExt` adds `seek_read`, unstable `seek_read_buf`, and `seek_write`. `OpenOptionsExt` controls access mode, share mode, custom flags, attributes, and security QoS flags. `OpenOptionsExt2` controls freezing access/write timestamps. `PermissionsExt` exposes raw file attributes. `MetadataExt` exposes `BY_HANDLE_FILE_INFORMATION`-style fields plus unstable by-handle/change-time fields. `FileTypeExt`, `FileTimesExt`, `symlink_file`, `symlink_dir`, and `junction_point` round out the surface.

## Control Flow
Most trait implementations delegate to inner Windows sys types through `AsInner` or `AsInnerMut`. Symlink and junction functions call `sys::fs::symlink_inner` or `sys::fs::junction_point` with file/directory mode. Permissions construction wraps raw attribute masks into `Permissions`.

## Dependencies
It depends on `crate::fs`, `crate::io::BorrowedCursor`, `crate::sys::fs`, `SystemTime`, sealed traits, and Windows API flag semantics represented in sys internals.

## Integration Points
This is the public `std::os::windows::fs` layer and is partly re-exported by the Windows prelude. It forwards user-visible builder options into `CreateFile`/`CreateFile2` behavior.

## Risks
Incorrect `OpenOptionsExt` flags can create security vulnerabilities, especially named-pipe impersonation when `security_qos_flags` is omitted. Raw attributes and by-handle metadata are platform-specific. Symlink creation depends on privileges or Developer Mode.

## Test/Build Signals
Windows std filesystem tests and doc tests should cover random-access I/O, share modes, metadata fields, symlink privilege failures, and cfg/feature gates for unstable extension traits.
