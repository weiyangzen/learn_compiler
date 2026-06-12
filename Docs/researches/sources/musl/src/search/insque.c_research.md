# Research: sources/musl/src/search/insque.c

## Purpose

Implements insque and remque for intrusive doubly-linked queue elements with next and prev fields at the start of the object.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `insque()`, `remque()`.

Data structures declared or defined here include: `struct node`.

## Control Flow

The queue helpers cast opaque objects to the local two-link node layout, splice an element after its predecessor for insertion, or reconnect neighboring next/prev links during removal.

## Dependencies

Included headers: `<search.h>`.

## Integration Points

Symbols such as `insque`, `remque` integrate this file with the `<search.h>` API family, caller-provided comparison/free callbacks, and caller-owned root/table storage.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Callbacks run under caller ownership assumptions, so comparison/free functions, duplicate keys, and tree/table mutation have to preserve documented ownership.

## Test/Build Signals

- Build signal: `sources/musl/src/search/insque.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: hsearch/lsearch/tsearch operations handle insertion, duplicate lookup, deletion, traversal, callback order, allocation failure, and empty structures correctly.
