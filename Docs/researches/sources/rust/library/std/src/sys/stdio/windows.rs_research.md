# Research: sources/rust/library/std/src/sys/stdio/windows.rs

## Purpose
Implements Windows stdio, including console-aware UTF-8/UTF-16 conversion and raw handle fallback for pipes/files.

## Important APIs and Data Structures
Defines `Stdin`, `Stdout`, `Stderr`, `IncompleteUtf8`, `STDIN_BUF_SIZE`, `get_handle`, `is_ebadf`, and `panic_output`. Helpers include `write_console_utf16`, `write_valid_utf8_to_console`, `read_u16s_fixup_surrogates`, `read_u16s`, and `utf16_to_utf8`.

## Control Flow
Handles are fetched fresh on every operation. Non-console handles use raw `Handle` reads/writes without closing the std handle. Console output writes raw bytes only when the console code page is UTF-8; otherwise it validates UTF-8, buffers incomplete code points, converts to UTF-16, and calls `WriteConsoleW`. Console input reads UTF-16 through `ReadConsoleW`, handles Ctrl-Z and Ctrl-C/Ctrl-Break behavior, fixes split surrogate pairs, and converts to UTF-8 while buffering partial bytes.

## Dependencies
Uses Win32 console APIs, Windows handles, UTF conversion APIs, `utf8_char_width`, and OS error helpers.

## Integration Points
Selected by `stdio/mod.rs` for Windows. `process/windows.rs` also calls `stdio::get_handle` when inheriting std handles for child processes.

## Risks
Console text conversion rejects invalid UTF-8 output and invalid UTF-16 input. Buffer sizing is capped to avoid Windows console heap limits. Windows 7 reports console write counts differently, forcing UTF-16 fallback.

## Test and Build Signals
`windows/tests.rs` in this directory checks zero-size UTF-16-to-UTF-8 conversion. Broader Windows stdio behavior is exercised by platform io tests.
