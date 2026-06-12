# Research: sources/rust/library/std/src/sys/io/error/windows.rs

## Purpose
Maps Windows `GetLastError` and Winsock error codes into Rust `io::ErrorKind`, and formats Windows error messages.

## Important APIs/Data Structures
Exports the target-local `errno`, `is_interrupted`, `decode_error_kind`, and `error_string` functions consumed by `std::io::Error` construction. The important data is the platform numeric error code and its mapping into `io::ErrorKind`.

## Control Flow
`errno` returns `api::get_last_error`. `decode_error_kind` first matches Win32 filesystem/system errors and then Winsock errors. `error_string` handles NTSTATUS values encoded with `FACILITY_NT_BIT` by formatting through `ntdll.dll`, otherwise uses `FormatMessageW` and trims trailing CRLF.

## Dependencies
Depends on Windows PAL `api` and `c`, `FormatMessageW`, `GetModuleHandleW`, `ptr`, and `String::from_utf16`.

## Integration Points
Selected for Windows by the error dispatcher and used by all Windows fs, handle, pipe, process, and socket code.

## Risks
Risks include incomplete mappings for new Windows errors, incorrect NTSTATUS/HRESULT handling, `FormatMessageW` failures, invalid UTF-16 from the OS, and semantic differences between Win32 and Winsock codes.

## Test/Build Signals
Signals include the sibling NTSTATUS formatting test and broad Windows I/O tests that assert error kinds.
