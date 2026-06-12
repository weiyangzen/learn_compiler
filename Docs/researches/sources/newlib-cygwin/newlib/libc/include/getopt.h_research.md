# Research: sources/newlib-cygwin/newlib/libc/include/getopt.h

## Purpose
This header declares GNU-style command-line option parsing APIs, including short options, long options, long-only options, and optional newlib reentrant variants.

## Important APIs/data structures
It defines `no_argument`, `required_argument`, and `optional_argument`, plus `struct option` with `name`, `has_arg`, `flag`, and `val`. Standard globals are `optarg`, `optind`, `opterr`, and `optopt`. It declares `getopt`, `getopt_long`, and `getopt_long_only`. Under `__need_getopt_newlib`, it defines `struct getopt_data`, initializer macros, aliases, and reentrant prototypes.

## Control flow
The header does not execute logic, but its comments document parser modes: require order, permute, and return in order. Implementations maintain scan state through globals or `getopt_data`.

## Dependencies
It includes `_ansi.h` and uses C++ linkage guards. Optional content is controlled by `__need_getopt_newlib`.

## Integration points
Application entry points and command-line tools include this header. Newlib internals can request reentrant parser declarations.

## Risks
Global parser state is not thread-safe; reentrant variants should be used where needed. Option permutation mutates `argv`, which can surprise callers.

## Test/build signals
Tests should cover short options, required and optional args, long options with `=` and separate values, permutation modes, `--`, errors, and reentrant state isolation.
