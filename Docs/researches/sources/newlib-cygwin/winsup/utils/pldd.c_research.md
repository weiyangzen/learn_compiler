# Research: sources/newlib-cygwin/winsup/utils/pldd.c

## Purpose

`pldd.c` implements the Cygwin `pldd` utility, which lists dynamic shared objects loaded into a target Cygwin process. It accepts exactly one Cygwin PID, maps it to a Windows PID through `/proc`, opens the Windows process, enumerates loaded modules, and prints each module path in POSIX form.

## Important APIs and Data Structures

- CLI metadata is held in `longopts` and `opts`, with `--help`, `--usage`, and `--version`.
- `/proc/<pid>/winpid` provides the native Windows process ID; `/proc/<pid>/exename` provides the executable name.
- Win32 APIs include `OpenProcess`, `EnumProcessModules`, and `GetModuleFileNameEx`.
- `cygwin_conv_path(CCP_WIN_W_TO_POSIX, ...)` converts wide Windows module names to Cygwin POSIX paths.

## Control Flow

`main()` parses options, verifies that exactly one PID remains, rejects PID zero, reads process metadata from `/proc`, attaches with `PROCESS_QUERY_INFORMATION | PROCESS_VM_READ`, prints the executable line, then enumerates `HMODULE` entries. The loop starts at index 1 so the executable itself is skipped and only dependent modules are printed.

## Dependencies

The file depends on Cygwin `/proc` process files, `cygwin_conv_path`, `cygwin/version.h`, Win32 process rights, and PSAPI module enumeration. It is Windows-specific and compiled with `UNICODE` and `PSAPI_VERSION 1`.

## Integration Points

This utility sits with other `winsup/utils` process inspection tools. It complements `ps` by using a Cygwin PID as input but crossing into Windows process/module APIs for implementation.

## Risks

The fixed `HMODULE hModules[1024]` buffer can truncate very large module lists without reporting overflow. PID parsing uses `atoi`, so malformed numeric strings may collapse to zero. The `/proc` reads allocate fixed-size path buffers and use `fscanf("%s")`, which assumes short process file contents.

## Test and Build Signals

Build signals include successful linkage against PSAPI and Cygwin path conversion APIs. Runtime signals are correct failures for missing or inaccessible PIDs, correct conversion of DLL paths to POSIX paths, and no listing of the executable itself.
