# Research: sources/musl/src/search/tsearch.h

## Purpose

Private binary-tree node layout and color/child helper macros used by musl tsearch-family files.

## Important APIs/Data Structures

Data structures declared or defined here include: `struct node`.

Important macros/constants in this file include: `MAXH`.

## Control Flow

The file implements a small libc entry point with direct validation, helper calls, and return-value propagation.

## Dependencies

Included headers: `<search.h>`, `<features.h>`.

Behavior depends on hidden internal ABI symbols.

## Integration Points

This file integrates with the `<search.h>` API family, caller-provided comparison/free callbacks, and caller-owned root/table storage.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Callbacks run under caller ownership assumptions, so comparison/free functions, duplicate keys, and tree/table mutation have to preserve documented ownership.

## Test/Build Signals

- Build signal: `sources/musl/src/search/tsearch.h` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: hsearch/lsearch/tsearch operations handle insertion, duplicate lookup, deletion, traversal, callback order, allocation failure, and empty structures correctly.
