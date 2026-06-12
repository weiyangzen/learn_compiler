# Research: sources/rust/library/std/src/sys/fs/windows.rs

## Purpose
Implements the Windows backend for `std::fs`, including file handles, opening modes, metadata, directory iteration, links, permissions, timestamps, canonicalization, copying, and existence checks.

## Important APIs/Data Structures
Key structures are `File`, `FileAttr`, `FileType`, `ReadDir`, `DirEntry`, `OpenOptions`, `FilePermissions`, `FileTimes`, `DirBuilder`, `DirBuff`, and `DirBuffIter`. Public functions include `readdir`, `unlink`, `rename`, `rmdir`, `remove_dir_all`, `readlink`, `symlink`, `link`, `stat`, `lstat`, `set_perm`, `set_times`, `canonicalize`, `copy`, `junction_point`, and `exists`.

## Control Flow
Path-based APIs convert Rust paths to Windows wide strings, open handles through `CreateFileW`, and then dispatch to handle methods or Win32/Nt metadata calls. Directory iteration wraps `FindFirstFileExW`/`FindNextFileW`, skips dot entries, and returns cached `WIN32_FIND_DATAW` metadata. Reparse point paths use explicit `FILE_FLAG_OPEN_REPARSE_POINT` behavior for no-follow operations, and recursive deletion delegates to `remove_dir_all_iterative` after opening the root safely.

## Dependencies
Depends on Windows PAL bindings in `crate::sys::pal::{api,c}`, handle wrappers, `WCStr`/wide path helpers, `SystemTime`, `Align8`, `cvt`, and submodules `dir` and `remove_dir_all`.

## Integration Points
This file is the primary implementation behind `std::fs::{File, OpenOptions, ReadDir, DirEntry, Metadata, Permissions}` on Windows. It also feeds raw-handle traits and receives helper behavior from the Windows path, handle, and time modules.

## Risks
Major risks are Windows semantic edge cases: readonly deletion, symlink versus junction handling, stale `FindFirstFileExW` metadata fallback, handle inheritance/security flags, manual truncate semantics for `CREATE_ALWAYS`, unaligned directory buffers, and preserving no-follow behavior for security-sensitive deletion.

## Test/Build Signals
Build coverage is gated to Windows and UWP/non-UWP cfg paths. Signals include standard library filesystem tests, Windows symlink/junction tests, metadata tests, raw handle tests, and any tests exercising `remove_dir_all`, `rename`, readonly unlink, timestamps, and directory iteration.
