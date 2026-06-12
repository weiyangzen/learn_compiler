# Research: sources/newlib-cygwin/winsup/utils/mingw/cygcheck.h

## Purpose
`cygcheck.h` provides the small shared package-version interface used by MinGW `cygcheck` components. It lets package database code in `dump_setup.cc` return installed package names and versions to `cygcheck.cc` package-info logic.

## Important APIs/Data Structures
- `struct pkgver` contains `char *name` and `char *ver`.
- `get_installed_packages(char **, size_t * = NULL)` returns a sorted, calloc-allocated, NULL-terminated array of `pkgver` records and can optionally return a count.

## Control Flow
The header has no runtime control flow. Consumers include it, then call `get_installed_packages` when they need the installed package database represented as package/version tuples.

## Dependencies
The header has no includes and relies on consumers already having C++ context and `size_t` available. The implementation resides in `dump_setup.cc`.

## Integration Points
`dump_setup.cc` implements `get_installed_packages`; `cygcheck.cc` uses it for `-c`, package info, installed/available comparisons, and package database searches. The interface is intentionally minimal so package state can be shared without exposing setup database parsing internals.

## Risks
Ownership is implicit: callers receive allocated records but the implementation frees only the array in some paths and does not consistently free nested `name`/`ver` allocations. Any new caller must inspect ownership expectations before keeping or freeing records. The optional count default makes this a C++-only header despite the C-like data structure.

## Test/Build Signals
Build signals are limited to consumers that include this header and link the `get_installed_packages` implementation from `dump_setup.cc`. Runtime coverage is visible through `cygcheck -c`, `cygcheck -n`, `cygcheck -i --inst`, and package find/list modes.
