# Research: sources/uclibc-ng/ldso/include/unsecvars.h

## Purpose
Defines environment variables that must be removed for secure/setuid dynamic-loader execution.

## Important APIs/Data Structures
Defines `UNSECURE_ENVVARS as a NUL-separated string containing LD_PRELOAD`, `LD_LIBRARY_PATH`, `LD_DEBUG`, `LD_DEBUG_OUTPUT`, `LD_TRACE_LOADED_OBJECTS`, `and TMPDIR`.

## Control Flow
No code is implemented here. Loader security code can iterate the concatenated string by NUL terminators.

## Dependencies
No includes. The consumer must understand the double-NUL-style string-list convention.

## Integration Points
Used by ldso environment sanitization when the process is considered secure.

## Risks
Missing unsafe variables can allow loader behavior to be influenced in privileged execution. Comments note glibc variables that uClibc may ignore, so future feature additions should update this list.

## Test/Build Signals
Secure-execution runtime tests should verify that listed variables are removed or ignored for setuid/setgid-style startup while normal execution still honors them where supported.
