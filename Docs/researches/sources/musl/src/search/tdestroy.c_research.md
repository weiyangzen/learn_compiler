# Research: sources/musl/src/search/tdestroy.c

## Purpose

This file walks and frees a tsearch tree, calling the user-supplied free callback on each key.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `tdestroy()`.

Important macros/constants in this file include: `_GNU_SOURCE`.

## Control Flow

Tree operations walk from the caller-owned root pointer using the comparison callback. Search returns an existing node, insertion links a new node and rebalances metadata, deletion handles child replacement/rebalancing, traversal calls user actions by visit order, and destruction recurses through children before freeing nodes.

## Dependencies

Included headers: `<stdlib.h>`, `<search.h>`, `"tsearch.h"`.

Runtime/library helpers referenced include: `free`.

## Integration Points

Symbols such as `tdestroy` integrate this file with the `<search.h>` API family, caller-provided comparison/free callbacks, and caller-owned root/table storage.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Callbacks run under caller ownership assumptions, so comparison/free functions, duplicate keys, and tree/table mutation have to preserve documented ownership.

## Test/Build Signals

- Build signal: `sources/musl/src/search/tdestroy.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: hsearch/lsearch/tsearch operations handle insertion, duplicate lookup, deletion, traversal, callback order, allocation failure, and empty structures correctly.
