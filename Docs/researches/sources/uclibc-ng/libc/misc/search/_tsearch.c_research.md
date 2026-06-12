# Research: sources/uclibc-ng/libc/misc/search/_tsearch.c

## Purpose

`_tsearch.c` is the shared implementation for the POSIX binary-tree search family and the GNU `tdestroy` extension.

## Important APIs and Data Structures

Important APIs are `tsearch`, `tfind`, `tdelete`, `twalk`, `and conditionally tdestroy. The internal node structure contains void *key`, `left`, `and right pointers. The implementation uses caller callbacks __compar_fn_t`, `__action_fn_t`, `and __free_fn_t`.

## Control Flow

`tsearch descends the tree by comparator result and allocates a new node at the missing link. tfind performs the same descent without allocation. tdelete locates a node`, `replaces it with an appropriate successor or child`, `frees the removed node`, `and returns the parent/current pointer convention used by this implementation. twalk recursively emits leaf`, `preorder`, `postorder`, `and endorder visits. tdestroy` recursively frees keys through the caller callback and then frees nodes.

## Dependencies

It depends on `<search.h>` for public types and traversal enums and `<stdlib.h>` for `malloc`/`free`. GNU-only `tdestroy` is gated by `__USE_GNU` and `L_tdestroy`.

## Integration Points

The wrapper files `tsearch.c`, `tfind.c`, `tdelete.c`, `twalk.c`, `and tdestroy.c` select individual branches from this shared implementation. The APIs integrate with callers that store opaque keys and define total ordering through the comparator.

## Risks

The tree is not balanced, so sorted insertion can degrade to linear depth and recursive `twalk`/`tdestroy` can overflow the stack on deep trees. Correctness depends on the comparator remaining stable and consistent for all inserted keys.

## Test/Build Signals

Build signals are one object per wrapper and conditional visibility of `tdestroy` under GNU feature exposure. Tests should cover insert/find/delete of leaf, one-child, and two-child nodes, traversal order callbacks, and destruction with a key-free callback.
