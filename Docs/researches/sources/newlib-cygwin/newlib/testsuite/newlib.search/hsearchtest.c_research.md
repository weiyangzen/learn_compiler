# Research: sources/newlib-cygwin/newlib/testsuite/newlib.search/hsearchtest.c

## Purpose
This NetBSD-derived test validates the POSIX `hcreate`, `hsearch`, and `hdestroy` hash-table APIs. It checks insertions, lookups, duplicate behavior, missing keys, and pointer stability across lookups.

## Important APIs/Data Structures
The test uses `ENTRY e`, result pointers from `hsearch`, and a `TEST` macro that calls `testfail`. Keys are dynamically allocated one-character strings created with `strdup`; `data` stores small integer values cast through `void *`.

## Control Flow
`main` creates a hash table, inserts 26 lowercase keys to force collisions, looks each one up, verifies a duplicate insert/find does not overwrite data, checks an absent uppercase key, performs two lookups with reused key storage, then destroys the table.

## Dependencies
It depends on `<search.h>`, `<stdlib.h>`, `<stdio.h>`, and `<string.h>`. The comment notes that `hsearch` keeps the provided key pointer, so allocated keys must remain valid.

## Integration Points
This is a standalone testsuite executable for `newlib.search`. It validates libc search API behavior independent of the broader newlib internals.

## Risks
The allocated keys are not freed before `hdestroy`, so leak checkers may report noise. The test casts integers through pointers, which is common in old C tests but can be sensitive on unusual architectures.

## Test/Build Signals
Success exits 0. Any failed condition prints `TEST FAILED` with file and line and exits 1.
