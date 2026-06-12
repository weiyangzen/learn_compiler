# Research: sources/valgrind/memcheck/tests/arm64-freebsd/Makefile.am

## Purpose
This Automake file defines the arm64 FreeBSD Memcheck scalar argument trace test.

## Important APIs/Data Structures
It registers `filter_stderr`, `filter_arg_check`, `scalar_arg_check.vgtest`, `scalar_arg_check.stderr.exp`, and `check_PROGRAMS = scalar_arg_check`, with 64-bit compile flags.

## Control Flow
Automake includes common rules, distributes filters and expected fixtures, builds `scalar_arg_check`, and applies `@FLAG_M64@` to C/C++/assembler flags.

## Dependencies
It depends on `Makefile.tool-tests.am`, configure flag substitutions, and the source/filter files in this directory.

## Integration Points
The top-level Memcheck test suite enters this directory when `VGCONF_PLATFORMS_INCLUDE_ARM64_FREEBSD` is enabled. It parallels the amd64 FreeBSD scalar arg check.

## Risks
The file is minimal; all behavior depends on the helper header and filter. Enabling it for the wrong OS would make syscall assumptions invalid.

## Test/Build Signals
Successful build produces `scalar_arg_check`; passing test output is normalized by `filter_arg_check`.
