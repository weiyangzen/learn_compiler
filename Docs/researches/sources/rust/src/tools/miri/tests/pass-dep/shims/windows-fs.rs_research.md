# Research: sources/rust/src/tools/miri/tests/pass-dep/shims/windows-fs.rs

## Purpose
Windows-only coverage for low-level filesystem shims: file creation modes, directory/reparse opening, delete/move, NtRead/NtWrite, metadata, handle duplication, seeking, and flushing.

## Important APIs/Data Structures
- Entry points and helpers: `main`, `test_create_dir_file`, `test_create_normal_file`, `test_create_always_twice`, `test_open_always_twice`, `test_open_dir_reparse`, `test_delete_file`, `test_ntstatus_to_dos`, `test_file_read_write`, `test_set_file_info`, `test_dup_handle`, `test_file_seek`, `test_flush_buffers`, `test_move_file`, `to_wide_cstr`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `windows_sys::Wdk::Storage::FileSystem::`, `windows_sys::Win32::Foundation::`, `windows_sys::Win32::Storage::FileSystem::`, `windows_sys::Win32::System::IO::IO_STATUS_BLOCK`, `windows_sys::Win32::System::Threading::GetCurrentProcess`, `std/core::io::`, `std/core::mem::zeroed::`, `std/core::os::windows::ffi::OsStrExt`, `std/core::os::windows::io::`, `std/core::path::Path`.

## Control Flow
`main` drives the scenario by invoking `test_create_dir_file`, `test_create_normal_file`, `test_create_always_twice`, `test_open_always_twice`, `test_open_dir_reparse`, `test_delete_file`, `test_ntstatus_to_dos`, `test_file_read_write`, `test_file_seek`, `test_set_file_info`, `test_dup_handle`, `test_flush_buffers`, `test_move_file`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: `//@only-target: windows # this directly tests windows-only functions`; `//@compile-flags: -Zmiri-disable-isolation`.
- Source dependencies include local modules `utils`; imports `std::io::{ErrorKind, Read, Seek, SeekFrom, Write}`, `std::os::windows::ffi::OsStrExt`, `std::os::windows::io::{AsRawHandle, FromRawHandle}`, `std::path::Path`, `std::{fs, mem, ptr}`, `windows_sys::Wdk::Storage::FileSystem::{NtReadFile, NtWriteFile}`, `windows_sys::Win32::Foundation::{
    CloseHandle, DUPLICATE_SAME_ACCESS, DuplicateHandle, ERROR_ACCESS_DENIED, ERROR_ALREADY_EXISTS,
    ERROR_IO_DEVICE, FALSE, GENERIC_READ, GENERIC_WRITE, GetLastError, RtlNtStatusToDosError,
    STATUS_ACCESS_DENIED, STATUS_IO_DEVICE_ERROR, STATUS_SUCCESS, SetLastError,
}`, `windows_sys::Win32::Storage::FileSystem::{
    BY_HANDLE_FILE_INFORMATION, CREATE_ALWAYS, CREATE_NEW, CreateFileW, DeleteFileW,
    FILE_ALLOCATION_INFO, FILE_ATTRIBUTE_DIRECTORY, FILE_ATTRIBUTE_NORMAL, FILE_BEGIN,
    FILE_CURRENT, FILE_END_OF_FILE_INFO, FILE_FLAG_BACKUP_SEMANTICS, FILE_FLAG_OPEN_REPARSE_POINT,
    FILE_SHARE_DELETE, FILE_SHARE_READ, FILE_SHARE_WRITE, FileAllocationInfo, FileEndOfFileInfo,
    FlushFileBuffers, GetFileInformationByHandle, MoveFileExW, OPEN_ALWAYS, OPEN_EXISTING,
    SetFileInformationByHandle, SetFilePointerEx,
}`; external crates/APIs `windows_sys::Wdk::Storage::FileSystem::, windows_sys::Win32::Foundation::, windows_sys::Win32::Storage::FileSystem::, windows_sys::Win32::System::IO::IO_STATUS_BLOCK, windows_sys::Win32::System::Threading::GetCurrentProcess`.

## Integration Points
- This is a Miri pass-dep platform shim test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It binds directly to Windows system APIs through `windows_sys`, so the Rust test doubles as low-level platform-shim coverage.

## Risks
- This file depends on precise Windows error codes and handle semantics; path encoding, share modes, and file-info structures are the common regression points.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.
- Platform cfgs and harness target filters are significant; running this outside its intended target can make failures meaningless.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Error-signal coverage: expected errno, `ErrorKind`, or Windows last-error values are part of the success criteria, not incidental diagnostics.
