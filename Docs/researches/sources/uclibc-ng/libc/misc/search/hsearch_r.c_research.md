# Research: sources/uclibc-ng/libc/misc/search/hsearch_r.c

## Purpose

`hsearch_r.c` selects the reentrant hash-table lookup/insert branch from the shared hash-search implementation.

## Important APIs and Data Structures

The file defines `L_hsearch_r` and includes `"_hsearch_r.c"`. The selected public API is `hsearch_r`; the data structures and helpers are supplied by the included shared implementation.

## Control Flow

The preprocessor enables only the `hsearch_r` branch. At runtime it hashes a key, probes with double hashing, returns existing entries, or inserts on `ENTER`.

## Dependencies

It depends on the wrapper macro contract used by `"_hsearch_r.c"` and on the headers included by that shared implementation.

## Integration Points

This wrapper creates a separate libc translation unit and object file for the selected symbol listed in `libc/misc/search/Makefile.in`.

## Risks

The wrapper relies on `_hsearch_r.c` for argument handling and table invariants; the key risks are null keys, full tables, and collision-heavy workloads.

## Test/Build Signals

Build signals are successful compilation of this wrapper and a resulting object exporting `hsearch_r` without also exporting unrelated branches from `"_hsearch_r.c"`.
