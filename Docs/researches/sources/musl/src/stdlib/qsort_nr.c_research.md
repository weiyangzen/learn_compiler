# Research: sources/musl/src/stdlib/qsort_nr.c

## Purpose

provides a non-recursive-context qsort_r variant adapter for comparators with an extra argument.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `wrapper_cmp()`, `qsort()`.

Important macros/constants in this file include: `_BSD_SOURCE`.

## Control Flow

The implementation is direct arithmetic or forwarding control flow: compute absolute values/quotients, call the wider conversion primitive, or format into a caller/static buffer and return the result.

## Dependencies

Included headers: `<stdlib.h>`.

## Integration Points

Symbols such as `wrapper_cmp`, `qsort` integrate this file with the standard C conversion/search/sort/arithmetic interfaces and shared scanner/formatter internals where used.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

## Test/Build Signals

- Build signal: `sources/musl/src/stdlib/qsort_nr.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: conversion/search/sort tests cover boundary values, errno/end-pointer behavior, comparator ordering, NaN/Inf formatting, and zero-length inputs.
