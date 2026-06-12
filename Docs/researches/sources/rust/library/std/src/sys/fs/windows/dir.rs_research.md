# Research: sources/rust/library/std/src/sys/fs/windows/dir.rs

## Purpose
Adds Windows directory-handle support for the unstable `std::fs::Dir` APIs and relative file opening through a directory handle.

## Important APIs/Data Structures
Defines `Dir { handle: Handle }`, `Dir::open`, `Dir::open_file`, `open_with_native`, `open_file_native`, and raw handle conversions for `fs::Dir`. The internal `nt_create_file` wrapper calls `NtCreateFile` with a parent `OBJECT_ATTRIBUTES` root.

## Control Flow
Absolute paths bypass the directory handle and use `File::open`; relative paths are converted to UTF-16 without a trailing NUL, attached to `OBJECT_ATTRIBUTES.RootDirectory`, and opened with `FILE_NON_DIRECTORY_FILE`. Directory handles themselves are opened with `CreateFileW` plus `FILE_FLAG_BACKUP_SEMANTICS`.

## Dependencies
Depends on Windows raw handle traits, `UnicodeStrRef`, `WinError`, `OpenOptions`, `File`, `Handle`, `WCStr`, `with_native_path`, and `NtCreateFile`/`CreateFileW` bindings.

## Integration Points
Integrates with `std::fs::Dir` through `FromInner`/`IntoInner` and unstable `dirfd`/`dirhandle` raw-handle traits. It reuses `debug_path_handle` from the parent Windows fs module for diagnostics.

## Risks
Risks center on unsafe `OBJECT_ATTRIBUTES` pointer lifetimes, correct trimming of the NUL terminator, adding `SYNCHRONIZE` and synchronous options for later operations, and preserving the absolute-path bypass so `NtCreateFile` is not called with an invalid rooted absolute path.

## Test/Build Signals
Test signals are Windows-only builds with unstable dir-handle features, raw handle conversion tests, and relative open tests from an open directory. NTSTATUS-to-DOS error conversion paths need Windows runtime coverage.
