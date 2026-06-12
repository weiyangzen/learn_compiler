# Research: sources/uclibc-ng/libc/unistd/getopt.c

## Purpose

Provides the GNU-compatible getopt implementation used when `UCLIBC_HAS_GNU_GETOPT` is enabled.

## Important APIs/Data Structures

Defines global parser variables, `_getopt_internal`, reentrant `_getopt_internal_r`, option-ordering modes, long-option support hooks, and uses `struct _getopt_data` from `getopt_int.h`.

## Control Flow

The parser initializes ordering mode, optionally permutes non-option argv entries, recognizes short and long options, assigns `optarg`, reports ambiguous/missing/unknown options, and updates global or reentrant state.

## Dependencies

Depends on standard headers, `<getopt.h>`, `bits/getopt_int.h`, feature macros, and optional wchar support.

## Integration Points

Integrated with GNU getopt/getopt_long builds and applications relying on GNU option permutation and long-option semantics.

## Risks

This is behaviorally sensitive compatibility code; small changes can break command-line parsing edge cases across many programs.

## Test/Build Signals

Signals are getopt conformance tests for permutation, POSIXLY_CORRECT, long options, optional arguments, ambiguous abbreviations, and reset behavior.
