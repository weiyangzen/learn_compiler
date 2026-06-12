# Research: sources/uclibc-ng/libc/misc/search/hsearch.c

## Purpose

`hsearch.c implements the non-reentrant hcreate`, `hsearch`, `and hdestroy` APIs by forwarding to the reentrant hash-table functions with one static global table.

## Important APIs and Data Structures

Important APIs are `hsearch`, `hcreate`, `and hdestroy. The important data structure is the static struct hsearch_data htab`, shared by all calls to the non-reentrant API.

## Control Flow

`hcreate` calls `hcreate_r(nel, &htab)`. `hsearch` calls `hsearch_r(item, action, &result, &htab)` and returns the resulting `ENTRY *`. `hdestroy` calls `hdestroy_r(&htab)`.

## Dependencies

It depends on `<search.h>` and on the reentrant implementations supplied by `_hsearch_r.c` wrappers. It does not define locking around the global table.

## Integration Points

This file integrates the POSIX non-reentrant hsearch ABI with the shared reentrant engine and gives programs that use the older global-table interface a libc symbol.

## Risks

The static global table is process-global and not independently synchronized here. Concurrent callers or mixed `hcreate`/`hdestroy` lifetimes can race unless external locking is used.

## Test/Build Signals

Build signals are links resolving `hcreate`, `hsearch`, `and hdestroy` plus reentrant symbols. Tests should include normal create/search/destroy sequencing and duplicate create attempts through the global table.
