# Research: sources/rust/library/test/src/term/win.rs

## Purpose
Implements Windows console coloring using Win32 console APIs.

## Important APIs/data structures
`WinConsole<T>` stores the wrapped writer, default foreground/background colors, and current colors. FFI structs mirror `SMALL_RECT`, `COORD`, and `CONSOLE_SCREEN_BUFFER_INFO`. Helpers convert between libtest color numbers and Win32 attribute bits.

## Control flow
`new` queries current console attributes or falls back to white on black. `fg` changes foreground and calls `apply`; `reset` restores defaults. `apply` flushes buffered output, gets stdout handle, and calls `SetConsoleTextAttribute`.

## Dependencies
Depends on `kernel32` FFI and the parent `Terminal` trait and color constants.

## Integration points
Used by `term::stdout` on Windows if terminfo initialization fails.

## Risks
Unsafe FFI must match Win32 layouts. The code applies attributes to `STD_OUTPUT_HANDLE`, with comments noting stderr redirection fragility.

## Test/build signals
Windows builds validate FFI declarations. Runtime signal is correct colored output and reset behavior in a Windows console.
