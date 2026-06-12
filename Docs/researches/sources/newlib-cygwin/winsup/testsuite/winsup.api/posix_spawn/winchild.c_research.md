# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/posix_spawn/winchild.c

## Purpose
Native Win32 helper executable used by spawn tests to validate current directory and standard handle properties.

## Important APIs/Data Structures
Important API calls and families: `GetStdHandle`, `NtQueryObject`, `malloc`, `free`.
Key functions in this file: `wmain`.

## Control Flow
The parent builds spawn file actions or attributes, starts either itself in child-checking mode or a helper executable, waits for completion, and validates child status.

## Dependencies
System includes: `<windows.h>`, `<winternl.h>`, `<ctype.h>`, `<stdio.h>`, `<stdlib.h>`.
Important defines/macros visible here: `WIN32_LEAN_AND_MEAN`.

## Integration Points
Shares `posix_spawn/test.h`; several tests spawn `/proc/self/exe` or a companion helper to validate post-spawn state.
Crosses the Cygwin/POSIX and native Win32 boundary, validating path translation or native handle visibility.

## Risks
Spawn tests depend on exact errno/status propagation and on helper programs being built and found at expected paths.
Windows-specific APIs, libraries, or handle semantics make behavior sensitive to Cygwin/MinGW build configuration and host OS differences.

## Test/Build Signals
Spawn tests report file/line errors through `error_at_line` helpers and require child exit status zero except for expected-error probes.
