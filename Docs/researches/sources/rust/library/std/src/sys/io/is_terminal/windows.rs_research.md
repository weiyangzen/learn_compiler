# Research: sources/rust/library/std/src/sys/io/is_terminal/windows.rs

## Purpose
This file implements Windows terminal detection, including native consoles and MSYS/Cygwin pseudo-terminals.

## Important APIs/Data Structures
It exposes `is_terminal`, with internal helpers `handle_is_console` and `msys_tty_on`. It uses `BorrowedHandle`, `GetConsoleMode`, `GetFileType`, and `GetFileInformationByHandleEx`.

## Control Flow
`is_terminal` borrows the handle and calls `handle_is_console`. Null handles return false. `GetConsoleMode` success returns true for native consoles. Otherwise the code checks whether the handle is a pipe, reads its file name into a fixed `FILE_NAME_INFO` buffer, converts the valid UTF-16 portion, extracts the final path component, and recognizes names beginning with `msys-` or `cygwin-` and containing `-pty`.

## Dependencies
It depends on Windows raw handle traits, `c_void`, and Windows PAL constants/functions.

## Integration Points
Selected by `sys/io/mod.rs` for Windows. It supports the public `IsTerminal` API for stdio and other handle-owning types.

## Risks
The MSYS/Cygwin detection is heuristic and can produce false negatives if naming changes. The code bounds-checks `FileNameLength` to avoid out-of-range slicing. Native console detection must treat null handles as no console.

## Test/Build Signals
Windows terminal tests, console/pipe integration tests, and MSYS/Cygwin environments are the main signals. No file-local tests exist.
