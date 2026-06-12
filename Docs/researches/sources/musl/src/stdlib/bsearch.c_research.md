# Research: sources/musl/src/stdlib/bsearch.c

## Purpose

implements binary search over a sorted array with a caller comparator.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `int()`.

## Control Flow

The search halves the remaining element count, compares the key with the middle element, and narrows the base/count until a match is found or the range is exhausted.

## Dependencies

Included headers: `<stdlib.h>`.

## Integration Points

Symbols such as `int` integrate this file with the standard C conversion/search/sort/arithmetic interfaces and shared scanner/formatter internals where used.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

## Test/Build Signals

- Build signal: `sources/musl/src/stdlib/bsearch.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: conversion/search/sort tests cover boundary values, errno/end-pointer behavior, comparator ordering, NaN/Inf formatting, and zero-length inputs.
