# Research: sources/musl/src/search/lsearch.c

## Purpose

Implements lfind and lsearch linear array lookup helpers with caller-provided comparison and element size.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `int()`.

## Control Flow

The lookup scans each existing element and invokes the caller comparator. lfind returns the matching element or NULL, while lsearch appends a copy of the key to the array and increments the element count when no match exists.

## Dependencies

Included headers: `<search.h>`, `<string.h>`.

Runtime/library helpers referenced include: `memcpy`.

## Integration Points

Symbols such as `int` integrate this file with the `<search.h>` API family, caller-provided comparison/free callbacks, and caller-owned root/table storage.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Callbacks run under caller ownership assumptions, so comparison/free functions, duplicate keys, and tree/table mutation have to preserve documented ownership.

## Test/Build Signals

- Build signal: `sources/musl/src/search/lsearch.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: hsearch/lsearch/tsearch operations handle insertion, duplicate lookup, deletion, traversal, callback order, allocation failure, and empty structures correctly.
