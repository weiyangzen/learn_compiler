# Research: sources/newlib-cygwin/winsup/utils/minidumper.cc

## Purpose
`minidumper.cc` implements a Cygwin utility that writes a Windows minidump for a target Win32 PID, then by default terminates the dumped process to match legacy dumper behavior.

## Important APIs/Data Structures
- Global booleans `verbose` and `nokill` control diagnostics and whether the process is terminated.
- `filter_minidump_type` queries `dbghelp.dll` version via `ImagehlpApiVersionEx` and masks unsupported default `MINIDUMP_TYPE` flags.
- `minidump` opens the dump file and process, calls `MiniDumpWriteDump`, and conditionally calls `TerminateProcess`.
- Command options include `--type`, `--nokill`, `--verbose`, `--quiet`, and `--version`.

## Control Flow
`main` parses options, converts the requested output filename from POSIX to Win32, extracts a basename, parses the Win32 PID, chooses default or explicit minidump flags, filters defaults for the available dbghelp version, and calls `minidump`. The dump filename is always `<basename>.dmp`.

## Dependencies
The file depends on Cygwin path conversion (`cygwin_conv_path`), Cygwin version macros, Win32 process/file APIs, and DbgHelp `MiniDumpWriteDump`. The utility links against `dbghelp`.

## Integration Points
The utility complements Cygwin crash/debug tooling but operates on Win32 PIDs. Its source-level integration point is DbgHelp's `MiniDumpWriteDump` plus Cygwin path conversion for the output name.

## Risks
`OpenProcess` requests terminate rights even when `--nokill` is used, which can fail under restricted permissions. Error reporting is terse and does not include detailed Win32 error codes. Explicit `--type` values bypass filtering, which is useful for future flags but can fail on older dbghelp versions.

## Test/Build Signals
Source-visible build signals are the `<dbghelp.h>`, `<windows.h>`, Cygwin path/version, and getopt includes. Runtime smoke tests include `minidumper -V`, invalid PID handling, `--nokill` against a test process, and verifying that a `.dmp` file is created.
