# Research: sources/uclibc-ng/libc/unistd/getopt_int.h

## Purpose

Declares internal data structures and prototypes shared by GNU getopt implementation files.

## Important APIs/Data Structures

Defines `_getopt_internal`, ordering enum values `REQUIRE_ORDER`, `PERMUTE`, `RETURN_IN_ORDER`, `struct _getopt_data`, and `_GETOPT_DATA_INITIALIZER`.

## Control Flow

No runtime flow exists; source files instantiate and mutate `_getopt_data` during parsing.

## Dependencies

Depends on prior definitions of small integer helper types and public `struct option` from `<getopt.h>` consumers.

## Integration Points

Integrated with `getopt.c` and any internal getopt_long implementation using reentrant parser state.

## Risks

Structure layout changes must be synchronized with all parser code and can affect reentrancy/thread-safety assumptions.

## Test/Build Signals

Signals are successful GNU getopt builds and tests using multiple parser states.
