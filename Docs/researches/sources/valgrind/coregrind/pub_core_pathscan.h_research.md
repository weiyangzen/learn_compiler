# Research: sources/valgrind/coregrind/pub_core_pathscan.h

## Purpose
Declares helpers for locating executables through `PATH` and extracting interpreter information.

## Important APIs/Data Structures
Exports `VG_(find_executable)(const HChar* exec)` and `VG_(try_get_interp)(const HChar* args_exe, HChar* interp_out, SizeT max_interp_len)`.

## Control Flow
Startup or child tracing asks for an executable path, then optionally reads interpreter metadata into a caller-provided buffer.

## Dependencies
Includes `pub_core_basics.h`.

## Integration Points
Feeds command-line processing, executable validation, loader setup, and child `execve` tracing decisions.

## Risks
Search semantics must match user expectations and security constraints. `try_get_interp` depends on caller buffer sizing and executable format parsing.

## Test/Build Signals
Tests should cover absolute paths, relative paths, PATH lookup, missing/non-executable files, scripts/interpreters, and buffer-size limits.
