# Research: sources/ninja/src/getopt.h

## Purpose

Declares the bundled getopt-compatible API and long-option structure.

## Important APIs/Data Structures

Defines `no_argument`, `required_argument`, `OPTIONAL_ARG`, `GETOPT_LONG_OPTION_T`/`option`, external getopt globals, and prototypes for `getopt`, `getopt_long`, and `getopt_long_only`.

## Control Flow

The header exposes C linkage for C++ callers and suppresses the `getopt` prototype on AIX.

## Dependencies

Depends only on C/C++ linkage macros and its companion implementation.

## Integration Points

Included by the bundled parser and any Ninja CLI code that needs portable long-option handling.

## Risks

Macro names and globals intentionally match traditional getopt, so collisions with system headers are possible if included inconsistently.

## Test/Build Signals

Compile signal is clean inclusion from both C and C++; runtime behavior is provided by `getopt.c`.
