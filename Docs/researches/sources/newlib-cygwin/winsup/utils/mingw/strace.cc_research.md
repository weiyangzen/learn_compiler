# Research: sources/newlib-cygwin/winsup/utils/mingw/strace.cc

## Purpose
`strace.cc` implements the MinGW-built Cygwin `strace` utility. It creates or attaches to a process under the Windows debug API, receives Cygwin trace messages through `OUTPUT_DEBUG_STRING_EVENT`, filters and formats them, and optionally follows child processes.

## Important APIs/Data Structures
- `child_list` tracks debugged Windows processes, process handles, timestamp state, and linked-list membership.
- `linebuf` builds quoted Windows command lines for `CreateProcess`.
- `mnemonic_table` maps trace mask names to `_STRACE_*` bit values.
- Dynamically loaded `cygwin_internal` provides PID translation, trace toggling, argv retrieval, drive-map allocation, and Cygwin-specific process information.
- `drive_map` supports conversion of native NT object names in DLL load events.

## Control Flow
`main` initializes TLS padding for reliable Cygwin calls, then calls `main2`. `main2` loads `cygwin1.dll`, parses options, opens output, computes the trace mask, and either toggles tracing for an existing PID or runs `dostrace`. `dostrace` creates a child with debug flags or attaches to an existing process, then `proc_child` loops over `WaitForDebugEvent`. Debug events are logged, child processes are added/removed, and Cygwin debug strings are decoded by `handle_output_debug_string`.

## Dependencies
The file depends on Win32 debugging APIs (`CreateProcess`, `DebugActiveProcess`, `WaitForDebugEvent`, `ContinueDebugEvent`), ntdll process/object queries, Cygwin strace constants, `gcc_seh.h`, and the shared MinGW path layer for command/output path conversion. The build links `-lntdll`.

## Integration Points
The utility communicates with traced Cygwin processes through the Cygwin strace debug-string protocol. It calls `cygwin_internal` operations such as `CW_STRACE_TOGGLE`, `CW_CYGWIN_PID_TO_WINPID`, `CW_WINPID_TO_CYGWIN_PID`, and drive-map operations. It shares `path.cc` with `cygcheck` for path conversion.

## Risks
The debug-string parser reads target process memory and manually rewrites output buffers, so malformed or unexpected strings can cause fragile behavior. Handle ownership is guarded by a `CloseHandle` wrapper to avoid closing child process handles accidentally. Following forks relies on clearing `DEBUG_ONLY_THIS_PROCESS`, which can fail on some systems. Output timing and buffering options change flushing behavior and can hide recent trace data until flushed.

## Test/Build Signals
Source-visible build signals are the Windows/NT, Cygwin strace, Cygwin config, SEH, path, and dynamic-load helper includes. Runtime smoke tests include `strace -V`, tracing a simple command, `strace -p <pid>`, `strace -T -p <pid>`, mask parsing with `-m syscall+startup`, and output file handling with `-o`.
