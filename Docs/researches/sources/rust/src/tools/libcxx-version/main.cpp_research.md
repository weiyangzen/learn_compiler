# Research: sources/rust/src/tools/libcxx-version/main.cpp

## Purpose

Prints the major version of the C++ standard library implementation in use, avoiding fragile shell probing across platforms.

## Important APIs/Data Structures

The program checks `_GLIBCXX_RELEASE` for libstdc++ and `_LIBCPP_VERSION` for libc++. For libc++ it converts the numeric `XXYYZZ` value to a string and prints the first two characters as the major version.

## Control Flow

At runtime it selects one preprocessor branch, writes `libstdc++ version: N` or `libc++ version: NN` to stdout, and returns 0. If neither macro is known, it writes an error and returns 1.

## Dependencies

Depends on the C++ compiler's standard library configuration macros and `<iostream>`.

## Integration Points

Used by build scripts or CI needing a portable standard library major-version signal.

## Risks

The libc++ substring assumption expects a two-digit major version. The unknown-library error string contains a typo but still conveys failure.

## Test/Build Signals

Build/run signals are successful C++ compilation and expected output under libstdc++ or libc++ environments.
