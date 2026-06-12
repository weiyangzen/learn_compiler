# Research: sources/newlib-cygwin/libgloss/mn10200/access.c

## Purpose
This mn10200 helper implements `access` by calling `stat`, treating directories as accessible, and checking `S_IWRITE` only when `W_OK` is requested.

## Important APIs/Data Structures
Important symbols: `access`. Syscall references: none visible in this file. Data structures/macros: `struct stat`.

## Control Flow
`access` builds a local `struct stat`, returns `-1` if `stat` fails, returns success for directories, validates write permission for `W_OK`, and otherwise returns success.

## Dependencies
It includes `fcntl.h`, `sys/stat.h`, `unistd.h` and relies only on the visible C library types/macros in those headers.

## Integration Points
It plugs a required Newlib/POSIX symbol so applications can link against the mn10200 board-support library even when the operation is only partially supported.

## Risks
Read and execute permissions are not independently checked, so this is a coarse compatibility helper rather than a complete access-control implementation.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that architecture `Makefile.inc` lists the companion CRT/syscall objects for the eval/sim libraries, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
