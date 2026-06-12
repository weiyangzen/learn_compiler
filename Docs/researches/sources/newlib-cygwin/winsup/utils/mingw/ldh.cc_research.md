# Research: sources/newlib-cygwin/winsup/utils/mingw/ldh.cc

## Purpose
`ldh.cc` is a small Windows subsystem helper that attempts to load a DLL path supplied after a `--` separator in the command line. It exits with success if `LoadLibraryExW` succeeds and with a failure status otherwise.

## Important APIs/Data Structures
- `WinMain` is the entry point, indicating a Windows GUI/subsystem helper rather than a normal console `main`.
- `GetCommandLineW` is parsed manually.
- `LoadLibraryExW(..., LOAD_WITH_ALTERED_SEARCH_PATH)` performs the actual DLL load.
- Exit codes are `0x0000` for success and `0x0100` for failure/no DLL path.

## Control Flow
`WinMain` scans the raw wide command line for a space followed by `-- `, advances past the separator, and treats the remaining string as the DLL path. If no path remains or loading fails, it exits with `0x0100`; otherwise it exits with `0`.

## Dependencies
This file depends only on Win32. It does not use Cygwin runtime services.

## Integration Points
It is likely used by higher-level DLL diagnostics or loader tests that need a process whose sole purpose is to load a target DLL under Windows loader rules.

## Risks
Command-line parsing is deliberately narrow and only recognizes a literal ` -- ` separator. Quoting, whitespace variants, or paths beginning unexpectedly could fail. The helper does not print diagnostics; callers must interpret the exit code.

## Test/Build Signals
Source-visible build signals are the single `<windows.h>` include and `WinMain` entry point. Runtime smoke tests can invoke the helper with `-- <dll>` and check success/failure exit codes for known-loadable and missing DLLs.
