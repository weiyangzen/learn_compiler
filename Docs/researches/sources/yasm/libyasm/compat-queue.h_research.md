# Research: sources/yasm/libyasm/compat-queue.h

## Purpose

`compat-queue.h` provides a bundled `<sys/queue.h>` implementation for platforms that do not supply one. It defines macro-based intrusive singly linked lists, singly linked tail queues, doubly linked lists, and doubly linked tail queues.

## Important APIs and Data Structures

- `SLIST_HEAD`, `SLIST_ENTRY`, and `SLIST_*` macros implement singly linked lists.
- `STAILQ_HEAD`, `STAILQ_ENTRY`, and `STAILQ_*` macros implement singly linked FIFO-friendly tail queues.
- `LIST_HEAD`, `LIST_ENTRY`, and `LIST_*` macros implement forward-traversed doubly linked lists with O(1) removal.
- `TAILQ_HEAD`, `TAILQ_ENTRY`, and `TAILQ_*` macros implement double-ended tail queues with forward and reverse traversal.
- Safe traversal variants such as `SLIST_FOREACH_SAFE`, `STAILQ_FOREACH_SAFE`, `LIST_FOREACH_SAFE`, and `TAILQ_FOREACH_SAFE` allow removal during iteration.

## Control Flow

Consumers embed the appropriate `*_ENTRY` field in their element struct and define a head with `*_HEAD`. Initialization macros set first/tail pointers. Insert/remove macros update embedded next and previous-pointer fields directly. Tail queue variants maintain a pointer to the final next slot, enabling O(1) tail insertion. Traversal macros expand into `for` loops over the embedded links.

## Dependencies

The header expects basic C struct and pointer semantics and uses `offsetof()` in `STAILQ_LAST`; an including translation unit must have the required standard definition available through the broader include stack. It deliberately defines `SYS_QUEUE_H` to behave like a system queue header replacement.

## Integration Points

Libyasm uses these macros for intrusive lists, including `STAILQ_HEAD(yasm_datavalhead, yasm_dataval)` and `STAILQ_ENTRY(yasm_bytecode)` in `bytecode.h`. Any source that manipulates bytecode or data-value lists indirectly relies on this compatibility layer when the platform lacks native queue macros.

## Risks

These are macros with no type checking beyond the compiler errors produced by field names. Removing an element not present in an `SLIST` or `STAILQ` can walk past NULL. The header guard name matches system `<sys/queue.h>`, so include order matters. Macro implementations evaluate some arguments multiple times and should be used with simple lvalues. Thread safety is entirely the caller's responsibility.

## Test and Build Signals

Build signals include successful compilation on platforms without native `<sys/queue.h>` and no macro conflicts on platforms that include this fallback. Runtime signals include list insertion/removal tests for head, middle, tail, empty-list transitions, safe traversal with removal, concatenation, reverse tail queue traversal, and bytecode/data-value list operations that preserve order.
