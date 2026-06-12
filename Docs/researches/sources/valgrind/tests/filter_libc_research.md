# Research: sources/valgrind/tests/filter_libc

## Purpose
This Perl filter normalizes libc, dynamic-loader, startup, syscall, and C++ allocation/deallocation frame spelling differences in Valgrind regression output.

## Important APIs/Data Structures
It is a streaming line filter with a sequence of regex substitutions and one skip condition for a known futex warning. There are no exported functions.

## Control Flow
For each input line it rewrites internal libc aliases, system library paths, loader frames, startup frames, generated syscall source locations, ppc64 libc-start line numbers, and C++ operator variants, drops standalone unexpected-futex warning lines, then prints the normalized line.

## Dependencies
Depends on Perl and on Valgrind output conventions for stack frames. The regex set encodes Linux, Darwin, FreeBSD, Solaris, and illumos path/function variants.

## Integration Points
Used by regression tests whose expected output should not depend on exact libc implementation, install path, or compiler-emitted operator spelling.

## Risks
Path and function matching can become stale as libc implementations change. Broad regexes may normalize away useful diagnostics if a test is specifically about those frames.

## Test/Build Signals
Successful signal is reduced platform noise in expected-output diffs. Syntax validity is checked by executing the filter in test pipelines.
