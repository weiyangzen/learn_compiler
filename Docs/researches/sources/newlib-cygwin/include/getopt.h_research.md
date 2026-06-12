# Research: sources/newlib-cygwin/include/getopt.h

## Purpose
Declares GNU/POSIX option parsing APIs and globals. It supplies `getopt`, `getopt_long`, `getopt_long_only`, and shared option-state variables when system declarations are missing or unsuitable.

## Important APIs/Data Structures
Globals are `optarg`, `optind`, `opterr`, and `optopt`. `struct option` describes long options with `name`, `has_arg`, `flag`, and `val`. Argument constants are `no_argument`, `required_argument`, and `optional_argument`. Function declarations cover `getopt`, `getopt_long`, `getopt_long_only`, and `_getopt_internal`, with compatibility branches for const prototypes and old C.

## Control Flow
Callers repeatedly invoke `getopt*` with argc/argv and option descriptions. The parser updates globals and returns option values until `-1`.

## Dependencies
No project headers are required; C++ linkage guards are present. Declaration behavior depends on configure macros such as `HAVE_DECL_GETOPT`.

## Integration Points
Used by command-line tools throughout GNU projects and newlib-cygwin components.

## Risks
Global parser state is not inherently reentrant. Prototype visibility can conflict with system `unistd.h`/libc declarations if configure macros are wrong. Optional arguments and `flag` semantics are easy to misuse.

## Test/Build Signals
Signals include C/C++ inclusion tests, command-line parser tests for short and long options, optional/required argument behavior, ordering modes, and builds on hosts with and without native declarations.
