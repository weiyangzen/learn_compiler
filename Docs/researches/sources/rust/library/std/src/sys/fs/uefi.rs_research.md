# Research: sources/rust/library/std/src/sys/fs/uefi.rs

## Purpose
This file implements the filesystem backend for UEFI. It adapts UEFI file protocols to the `std::sys::fs` API, including directory iteration, metadata, permissions, times, deletion, rename, and path resolution through device paths.

## Important APIs and Data Structures
- `File(uefi_fs::File)` wraps an internal UEFI file protocol handle.
- `FileAttr` stores raw UEFI attributes, file size, accessed/modified times, and creation time.
- `ReadDir(uefi_fs::File)` iterates directory entries using protocol reads.
- `DirEntry` stores copied metadata, file name, and full path.
- `OpenOptions` stores UEFI open mode plus append, truncate, and create_new booleans.
- `FileTimes` stores optional accessed and modified `SystemTime` values.
- `FilePermissions(bool)` maps to the UEFI read-only attribute.
- Nested module `uefi_fs` owns low-level protocol opening, info buffers, read/write, seek, delete, flush, mkdir, and time conversion.

## Control Flow
Open options maintain valid UEFI mode combinations; write and append imply read because UEFI requires read/write modes. `File::open` validates mode, checks `create_new`, opens by path, truncates if requested, and seeks to end for append. `readdir` opens a path, verifies directory type, and `ReadDir::next` skips `.` and `..`. Rename converts both paths to absolute device paths, verifies same disk, then changes the file name in the file info structure. Low-level `from_path` finds the best matching simple filesystem volume from device paths before opening the remaining path.

## Dependencies
The backend depends on `r_efi::protocols::file`, UEFI helper types such as `UefiBox`, device path helpers, `crate::path::absolute`, UEFI system time helpers, and `common::{Dir, copy, remove_dir_all}`. It uses `crate::sys::pal::unsupported` for missing features.

## Integration Points
`fs/mod.rs` selects this backend for `target_os = "uefi"`. The backend provides `std::fs` semantics over UEFI protocols while matching the internal type and function surface. `common::remove_dir_all` and `common::copy` are reused because the UEFI backend supplies file and directory primitives.

## Risks
UEFI does not support symlinks or locks. Duplicate file handles are unsupported. Rename only works within the same disk and depends on correct device path matching. Directory entry reads require dynamic `file::Info` buffer allocation based on `BUFFER_TOO_SMALL`. Time conversion depends on timezone handling for `EFI_UNSPECIFIED_TIMEZONE`.

## Test and Build Signals
Build signals include protocol function pointer signatures and helper compatibility. Runtime tests should cover valid/invalid open modes, create_new existence checks, directory iteration, rename across devices, permission bit preservation, and conversion of invalid UEFI times to `InvalidData`.
