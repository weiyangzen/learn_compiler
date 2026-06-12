# Research: sources/uclibc-ng/libc/misc/search/_lsearch.c

## Purpose

`_lsearch.c` is the shared implementation for linear table search APIs selected by `L_lfind` and `L_lsearch` wrappers.

## Important APIs and Data Structures

Important APIs are `lfind` and `lsearch`. The important data inputs are an arbitrary element `key`, a contiguous element array `base`, the in/out element count `size_t *nmemb`, element byte width `size`, and a caller-supplied comparison callback.

## Control Flow

`lfind` scans `*nmemb` elements in order, calling the comparator for each element and returning the first equal element pointer. `lsearch` calls `lfind`; when no match is found it copies the key bytes into the slot at `base + size * *nmemb`, increments `*nmemb`, and returns the inserted element pointer.

## Dependencies

The file depends on `<search.h> for declarations`, `<string.h> for memcpy`, `and the caller's comparator and storage capacity. It marks lfind` as a hidden libc definition.

## Integration Points

Wrapper files `lfind.c` and `lsearch.c` include this implementation with different `L_*` macros so each public API gets its own translation unit.

## Risks

The file assumes the caller-provided array has enough capacity for insertion. The arithmetic on `base` is written in a style accepted by the libc build compiler but would be nonportable in strict ISO C if `base` remains `void *`.

## Test/Build Signals

Build signals are separate `lfind.o` and `lsearch.o` objects. Tests should cover zero elements, first/last match, insertion, comparator behavior, and count updates.
