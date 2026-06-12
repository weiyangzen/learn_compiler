# Research: sources/musl/src/stdlib/qsort.c

## Purpose

implements qsort using musl smoothsort with cycle-leader rotations and comparator callbacks.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `pntz()`, `cycle()`, `shl()`, `shr()`, `sift()`, `trinkle()`, `__qsort_r()`, `qsort_r()`.

Important macros/constants in this file include: `_BSD_SOURCE`, `ntz`, `AR_LEN`, `AR_MASK`.

## Control Flow

The sort builds Leonardo heap metadata, repeatedly sifts/trinkles elements according to smoothsort rules, and swaps byte ranges through cycle buffers while invoking the caller comparator for ordering.

## Dependencies

Included headers: `<stdint.h>`, `<stdlib.h>`, `<string.h>`, `"atomic.h"`.

Runtime/library helpers referenced include: `close`, `free`, `memcpy`.

Behavior depends on weak aliases for public or compatibility symbols.

## Integration Points

Symbols such as `pntz`, `cycle`, `shl`, `shr`, `sift` integrate this file with the standard C conversion/search/sort/arithmetic interfaces and shared scanner/formatter internals where used.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

## Test/Build Signals

- Build signal: `sources/musl/src/stdlib/qsort.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: conversion/search/sort tests cover boundary values, errno/end-pointer behavior, comparator ordering, NaN/Inf formatting, and zero-length inputs.
