# Research: sources/newlib-cygwin/winsup/utils/mingw/cygwin-console-helper.cc

## Purpose
`cygwin-console-helper.cc` is a tiny helper process used to coordinate console or pseudo-console setup. It signals one event handle, optionally reports inherited standard handles through a pipe, then waits on a second event handle until the parent releases it.

## Important APIs/Data Structures
- Command-line arguments are numeric string encodings of Win32 `HANDLE` values.
- `SetConsoleCtrlHandler(NULL, TRUE)` disables normal Ctrl handling in the helper.
- `SetEvent`, `WaitForSingleObject`, `GetStdHandle`, `WriteFile`, and `CloseHandle` implement the synchronization and optional PTY reporting path.

## Control Flow
`main` requires at least two handle arguments after the program name. It disables console control handling, parses `argv[1]` as a ready event and signals it. If four arguments are present, it treats `argv[3]` as a pipe, writes `StdHandles=<in>,<out>` into it, and closes the pipe. Finally it parses `argv[2]` as the wait event and blocks forever until that event is signaled.

## Dependencies
The file depends only on Win32 and C stdio/stdlib functions. It is MinGW-built and does not use the Cygwin DLL.

## Integration Points
Parent-side code outside this file is expected to create the event and pipe handles, pass them as inheritable command-line values, and use the helper's lifetime as part of console setup.

## Risks
The helper trusts command-line handle values and does little validation. Invalid handles lead to failed signaling, failed writes, or indefinite waiting. The handle strings are parsed with `strtoull`, so truncation or architecture mismatch would break synchronization.

## Test/Build Signals
Source-visible build signals are the direct `<windows.h>` and `<stdio.h>` includes plus a normal `main` entry point. Runtime tests should create real inheritable event handles and, for PTY mode, verify the pipe receives the expected standard-handle line before the helper waits.
