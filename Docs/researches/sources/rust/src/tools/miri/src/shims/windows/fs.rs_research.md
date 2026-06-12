# Research: sources/rust/src/tools/miri/src/shims/windows/fs.rs

## Purpose

This file implements Windows filesystem shims for Miri. It translates Windows file APIs into Miri file-descriptor operations backed by host `std::fs` objects while preserving key Windows semantics such as HANDLE returns, metadata-only handles, directory handles, creation dispositions, last-error behavior, and NTSTATUS reporting.

## Important APIs/data structures

- `DirHandle` implements `FileDescription` for opened directories. It stores a `PathBuf`, supports metadata, and has a no-op destroy path.
- `MetadataHandle` implements `FileDescription` for Windows handles opened without read/write permissions. It stores a snapshot of `Metadata`.
- `CreationDisposition` models `CREATE_ALWAYS`, `CREATE_NEW`, `OPEN_ALWAYS`, `OPEN_EXISTING`, and `TRUNCATE_EXISTING`, with `CreationDisposition::new` validating Windows constants.
- `FileAttributes` is a bitflag wrapper for supported `CreateFileW` flags: normal, backup semantics, and open reparse point.
- `EvalContextExt` provides shims for `CreateFileW`, file metadata, file information mutation, flushing, moving, deleting, NT read/write, and file seeking.
- Helper functions `extract_windows_epoch` and `write_filetime_field` convert host `SystemTime` metadata into Windows `FILETIME` fields.

## Control flow

`CreateFileW` is the largest path. It asserts the Windows target, rejects isolation, resets last error to zero, decodes the wide path and scalar flags, validates share mode/security/template arguments, rejects invalid reparse/create combinations, and probes whether the target is a directory. It maps desired access to `OpenOptions`, builds the requested creation behavior, and returns either a file-backed `Handle::File`, a `DirHandle`, a `MetadataHandle`, or `Handle::Invalid` with last error set.

`GetFileInformationByHandle` decodes the structured handle, finds the file description, obtains metadata, derives Windows file attributes, writes timestamps and size/link/index fields into `BY_HANDLE_FILE_INFORMATION`, and returns `TRUE` or `FALSE`.

`SetFileInformationByHandle` currently supports `FileEndOfFileInfo` and `FileAllocationInfo`, both on real `FileHandle` values. It validates buffer accessibility, reads the requested length/allocation size, and calls `set_len` when needed.

`NtWriteFile` and `NtReadFile` validate that event/APC/byte-offset/key parameters are unsupported null forms, project `IO_STATUS_BLOCK` fields, then call the `FileDescription` read/write path with callbacks that write both `Status` and `Information`.

`SetFilePointerEx` maps Windows seek constants to `SeekFrom` and optionally writes the new file pointer. `FlushFileBuffers`, `DeleteFileW`, and `MoveFileExW` are thin host-operation wrappers with Windows BOOL/last-error reporting.

## Dependencies

The file depends on `std::fs::{Metadata, OpenOptions}`, `std::io::SeekFrom`, `std::path::PathBuf`, and `std::time::SystemTime`. It integrates with Miri's `files` subsystem through `FdId`, `FdNum`, `FileDescription`, and `FileHandle`, and with Windows HANDLE encoding through `handle::EvalContextExt` and `Handle`.

Target constants are resolved through `eval_windows_u32` and target gating through `rustc_target::spec::Os`.

## Integration points

These methods are invoked from `windows/foreign_items.rs` for Windows file and NT I/O imports. File descriptors are stored in `this.machine.fds`, then exposed to interpreted code through packed Windows HANDLE values from `handle.rs`.

The implementation shares Miri's isolation policy via `check_no_isolation`, Miri's communication permission through `this.machine.communicate()`, and Miri's asynchronous I/O callback convention for reads and writes.

## Risks

Windows filesystem semantics are only partially modeled. Share modes must exactly match delete/read/write sharing, security attributes and template files are unsupported, and reparse points are only represented as a flag validation path. Directory detection before open is racy. Metadata-only handles snapshot metadata and can diverge from later host filesystem state.

Host APIs can expose non-Windows behavior, especially on Unix hosts. Comments note that short host reads/writes can become visible even though the shim models Windows as not having short reads/writes. Some conversions use `try_into().unwrap()` after prior assumptions, so incorrect layout or range assumptions would panic rather than return a Windows error.

## Test/build signals

The file relies on compiler type checking, target constant lookups, and runtime argument validation. It does not contain local tests. Build correctness depends on `FileDescription` method contracts and the Windows type layouts such as `BY_HANDLE_FILE_INFORMATION`, `IO_STATUS_BLOCK`, `FILE_END_OF_FILE_INFO`, and `FILE_ALLOCATION_INFO`.
