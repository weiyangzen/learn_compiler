# Research: sources/newlib-cygwin/newlib/libc/include/sys/queue.h

## Purpose
This BSD-derived header implements intrusive list and queue container macros for singly-linked lists, singly-linked tail queues, doubly-linked lists, and tail queues. It also provides legacy `insque`/`remque` helpers.

## Important APIs/Data Structures
Macro families include `SLIST_*`, `STAILQ_*`, `LIST_*`, and `TAILQ_*` declarations, entries, initializers, traversal, insertion, removal, concatenation, and swap operations. Optional debug structures/macros include `struct qm_trace`, `QMD_TRACE_*`, and trashing/checking helpers. `struct quehead` supports `insque` and `remque`.

## Control Flow
The generated macro code mutates caller-owned intrusive link fields. Singly-linked removals may scan from the head, tail queues maintain a pointer to the last next-pointer slot, and doubly-linked forms update back-pointers for O(1) removal. Debug branches add trace updates, poison removed links, and invariant checks.

## Dependencies
It includes `sys/cdefs.h` and relies on `NULL`, compiler inline support, and optionally kernel `panic` when invariant checks are enabled.

## Integration Points
Any Newlib or imported BSD code can embed queue entry fields inside its own structures and use these macros without allocation. C++ support is handled through `*_CLASS_*` forms and `QUEUE_TYPEOF`.

## Risks
Because these are intrusive macros, misuse can corrupt caller data structures with little type safety. Some operations evaluate arguments multiple times. Safe traversal macros must be used when removing during iteration. Debug trashing can expose stale-link assumptions.

## Test/Build Signals
Container unit tests should cover empty, singleton, multi-element, concat, swap, remove-during-iteration, head/tail insertion, and reverse traversal for every family. Debug builds with `QUEUE_MACRO_DEBUG_TRACE` and `QUEUE_MACRO_DEBUG_TRASH` should compile and catch deliberate misuse.
