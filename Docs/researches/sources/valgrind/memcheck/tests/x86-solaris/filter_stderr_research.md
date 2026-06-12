# Research: sources/valgrind/memcheck/tests/x86-solaris/filter_stderr

## Purpose
This shell script delegates x86 Solaris stderr normalization to the common Memcheck stderr filter one directory up.

## Important APIs and Data Structures
The only interface is the script entry point. It invokes `../filter_stderr "$@"`, preserving all arguments.

## Control Flow
The script starts with `/bin/sh` and immediately exec-style pipes no data itself; it simply runs the parent filter with the same command-line arguments.

## Dependencies
It depends on a working POSIX shell and the existence of `../filter_stderr` relative to the x86-solaris test directory.

## Integration Points
Valgrind `.vgtest` files can refer to this local script while sharing the generic Memcheck stderr normalization logic.

## Risks
The relative path is brittle if tests are run from an unexpected working directory or the parent filter moves.

## Test/Build Signals
Successful use produces the same normalized stderr as the common filter. Distribution inclusion is controlled by `dist_noinst_SCRIPTS` in the local Makefile.
