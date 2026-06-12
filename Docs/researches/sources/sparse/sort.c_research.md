# Research: sources/sparse/sort.c

## Purpose
`sort.c` implements `sort_list()`, a stable in-place sort for Sparse pointer lists. It avoids allocating a separate list and works over Sparse's circular block-based `struct ptr_list` representation.

## Important APIs/Data Structures
The exported API is `sort_list(struct ptr_list **plist, int (*cmp)(const void *, const void *))`. Internally, `array_sort()` insertion-sorts each list node's fixed-size array, and `merge_block_seqs()` merges sorted sequences of list blocks using a temporary buffer of `2 * LIST_NODE_NR` pointers.

## Control Flow
`sort_list()` first sorts every block independently. It then repeatedly merges runs of `blocks` list nodes, doubling the run size after each pass until the list is fully merged. `merge_block_seqs()` can skip already ordered blocks, move exhausted blocks from the second run before the first run, and flush buffered entries back to list nodes.

## Dependencies
The file depends on `lib.h` and `allocate.h` for `struct ptr_list`, `LIST_NODE_NR`, pointer-list macros, and tagged pointer extraction.

## Integration Points
Other Sparse components use `sort_list()` when deterministic pointer-list order is required. In this subset, `storage.c` uses it to order storage hash lists and verify collisions.

## Risks
The algorithm mutates circular list links while merging, so pointer-list invariants are critical. The stable order depends on `cmp(d1, d2) <= 0` selecting the first run. Empty list fragments are handled but called out in complexity comments as an assumption.

## Test/Build Signals
Signals include sorting empty, single-block, multi-block, already-sorted, reverse-sorted, duplicate-heavy, and empty-fragment lists. Optional `PARANOIA` assertions and `COVERAGE` markers provide debug-only validation.
