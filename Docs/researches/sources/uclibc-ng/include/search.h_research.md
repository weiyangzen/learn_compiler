# Research: sources/uclibc-ng/include/search.h

## Purpose

`search.h` declares System V/POSIX search utilities for linked lists, hash tables, binary search trees, and linear array search.

## Important APIs and Data Structures

Important definitions include `ACTION`, `ENTRY`, `struct hsearch_data`, `VISIT`, `comparator/action/free callback typedefs`, `and optional GNU struct qelem. APIs include insque`, `remque`, `hsearch`, `hcreate`, `hdestroy`, `reentrant hsearch_r family`, `tsearch/tfind/tdelete/twalk/tdestroy`, `and lfind/lsearch`.

## Control Flow

Runtime flow is implementation-provided: hash APIs operate on either a single global table or caller-owned `hsearch_data`; tree APIs call user comparators and traversal callbacks; linear search updates `nmemb` when inserting.

## Dependencies

Dependencies are `<features.h>` and `<stddef.h>` for `size_t`.

## Integration Points

It integrates with libc search implementations, portable utilities using POSIX search APIs, and GNU callers needing reentrant hash tables or tree destruction.

## Risks

Risks include global state in non-reentrant hash APIs, callback type mismatches, tree node ownership assumptions, and feature gates hiding GNU variants.

## Test and Build Signals

Signals include compiling SVID/XOPEN/GNU users and unit tests for hash insert/find, tree traversal/delete, and linear insert/find behavior.
