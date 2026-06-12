# Research: sources/uclibc-ng/libc/stdio/Makefile.in

## Purpose
Defines the stdio object list and conditional build composition for uClibc stdio.

## Important APIs/Data Structures
Important data are object variables such as stdio source lists, generated object lists, and feature-conditional additions for wchar, GNU, large-file, and unlocked variants.

## Control Flow
Make expands configuration flags into object lists, includes multi-implementation selector files, and contributes them to libc archives/shared objects.

## Dependencies
Depends on the top-level uClibc make variables and feature macros that decide which C files compile.

## Integration Points
This file is the build integration hub for `_stdio.h`, formatted I/O, scanf, stream, and wrapper sources.

## Risks
Misconfigured object lists can create missing public symbols or duplicate symbols, especially for selector files that include `_scanf.c`/`_vfprintf.c` with different `L_*` macros.

## Test/Build Signals
Build validation is the primary signal: configured builds with and without wchar, threads, GNU extensions, large-file support, and unlocked APIs should link cleanly.
