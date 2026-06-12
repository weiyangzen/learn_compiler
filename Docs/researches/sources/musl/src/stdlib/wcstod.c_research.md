# Research: sources/musl/src/stdlib/wcstod.c

## Purpose

converts wide-character strings to floating-point values using FILE-like scanning over wchar input.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `do_read()`, `wcstox()`, `wcstof()`, `wcstod()`, `wcstold()`.

## Control Flow

The converter constructs scanner state, skips leading space/sign/base syntax, accumulates through shared integer or floating conversion helpers, stores the end pointer when requested, and returns the appropriately typed result.

## Dependencies

Included headers: `"shgetc.h"`, `"floatscan.h"`, `"stdio_impl.h"`, `<wchar.h>`, `<wctype.h>`.

Runtime/library helpers referenced include: `read`.

## Integration Points

Symbols such as `do_read`, `wcstox`, `wcstof`, `wcstod`, `wcstold` integrate this file with the standard C conversion/search/sort/arithmetic interfaces and shared scanner/formatter internals where used.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

## Test/Build Signals

- Build signal: `sources/musl/src/stdlib/wcstod.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: conversion/search/sort tests cover boundary values, errno/end-pointer behavior, comparator ordering, NaN/Inf formatting, and zero-length inputs.
