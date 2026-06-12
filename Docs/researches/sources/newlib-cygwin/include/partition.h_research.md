# Research: sources/newlib-cygwin/include/partition.h

## Purpose
Declares a list-based disjoint-set partition for consecutive integer elements. It provides constant-time find and union behavior amortized across all classes through class-size tracking.

## Important APIs/Data Structures
`struct partition_elem` stores the class representative, next element, and class size. `struct partition_def` holds the element count and table; `partition` is its pointer typedef. APIs are `partition_new`, `partition_delete`, `partition_union`, `partition_print`, and the `partition_find` macro.

## Control Flow
Clients allocate a partition for `N` consecutive elements, call `partition_find` to read a representative, call `partition_union` to merge classes, then optionally print or delete. The macro directly indexes the element table.

## Dependencies
Uses C linkage guards and requires `FILE` for `partition_print`, so includers need an appropriate stdio declaration before using that prototype.

## Integration Points
Useful in compiler or linker analyses that group integer IDs, such as equivalence classes, alias sets, register classes, or section partitions.

## Risks
The `partition_find` macro performs no bounds checking and evaluates its arguments in macro context. The implementation contract assumes consecutive integer IDs from zero to `num_elements - 1`.

## Test/Build Signals
Unit tests should cover singleton initialization, repeated unions, union of already-related elements, invalid bounds behavior at callers, and print output. Build signals are prototypes resolving against the partition implementation.
