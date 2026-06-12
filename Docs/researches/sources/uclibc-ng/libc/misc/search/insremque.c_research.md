# Research: sources/uclibc-ng/libc/misc/search/insremque.c

## Purpose

`insremque.c` is the shared implementation for BSD/SVID intrusive doubly-linked queue helpers selected by `L_insque` and `L_remque`.

## Important APIs and Data Structures

Important APIs are `insque` and `remque`. Both operate on caller objects whose first fields match `struct qelem` from `<search.h>`, with `q_forw` and `q_back` links.

## Control Flow

`insque` initializes `elem` as a standalone node when `prev` is null; otherwise it inserts `elem` after `prev`, relinking the previous forward neighbor if present. `remque` reads the element's neighbors and reconnects them around `elem`.

## Dependencies

It depends on `<features.h>`, `<stddef.h>`, `and <search.h>`. It uses no allocator because queue nodes are owned by the caller.

## Integration Points

The wrapper files `insque.c` and `remque.c` include this file to expose separate libc symbols. It integrates with legacy code expecting intrusive queue manipulation from libc.

## Risks

The implementation trusts caller-provided pointers and object layout. Passing an object not shaped like `struct qelem`, removing an unlinked node with garbage links, or inserting an already-linked node can corrupt memory.

## Test/Build Signals

Build signals are separate `insque.o` and `remque.o` objects. Tests should cover inserting into an empty list, inserting in the middle, removing head/tail/middle nodes, and null neighbor handling.
