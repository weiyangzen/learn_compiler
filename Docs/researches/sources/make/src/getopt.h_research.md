# Research: sources/make/src/getopt.h

## Purpose
`getopt.h` declares the GNU getopt public interface used to parse short and long command-line options. In this source tree it provides the compatibility contract for `getopt`, `getopt_long`, `getopt_long_only`, and the shared parser state variables when the platform C library does not supply a suitable GNU interface.

## Important APIs and Data Structures
The global parser state is exposed through `optarg`, `optind`, `opterr`, and `optopt`. These are intentionally process-global because classic getopt APIs communicate the current option argument, current argv index, error-reporting preference, and last unknown option through global variables.

`struct option` describes a long option with `name`, `has_arg`, optional `flag`, and `val`. The `has_arg` values are represented by the macros `no_argument`, `required_argument`, and `optional_argument`.

The declared entry points are `getopt()`, `getopt_long()`, `getopt_long_only()`, and internal `_getopt_internal()`. Prototypes vary with `__STDC__` and `__GNU_LIBRARY__` to avoid conflicts with system headers on non-GNU libraries.

## Control Flow
This header has no runtime control flow. Its compile-time flow selects C or C++ linkage, decides whether to expose full prototypes or K&R-style declarations, and limits the `getopt()` prototype to GNU libc where conflicting declarations are less likely.

## Dependencies
The file depends only on compiler and libc feature macros such as `__cplusplus`, `__STDC__`, and `__GNU_LIBRARY__`. It is paired with implementation files such as `getopt.c` and `getopt1.c`; this report covers only the listed header and `getopt1.c`.

## Integration Points
Consumers include command-line parsing code that needs GNU-style long option support. `getopt1.c` includes this header and forwards `getopt_long()` and `getopt_long_only()` to `_getopt_internal()`.

## Risks
The global state variables make the API non-reentrant and require callers to reset `optind` for a fresh parse. The conditional prototype for `getopt()` exists because system libraries can disagree on constness; changing it can create compile failures on portability targets. `struct option` uses `int has_arg` rather than an enum for historical ABI/source compatibility.

## Test and Build Signals
Build coverage should verify compilation on systems with and without GNU libc, C++ inclusion, and callers using long option tables. Runtime behavior is primarily tested through the implementation files that consume these declarations.
