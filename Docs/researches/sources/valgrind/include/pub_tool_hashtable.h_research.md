# Research: sources/valgrind/include/pub_tool_hashtable.h

## Purpose

`pub_tool_hashtable.h` declares a generic separately chained hash table used by tools for keyed metadata. It provides simple keyed operations, generic equality comparison, iteration, conversion to arrays, statistics, and destruction.

## Important APIs and Data Structures

`VgHashNode` is the required node prefix: `next` followed by `key`. Tool-specific nodes can extend this layout by embedding these first fields. `VgHashTable` is opaque. APIs include `VG_(HT_construct)`, `VG_(HT_count_nodes)`, `VG_(HT_add_node)`, `VG_(HT_lookup)`, `VG_(HT_remove)`, `VG_(HT_gen_lookup)`, `VG_(HT_gen_remove)`, `VG_(HT_print_stats)`, `VG_(HT_to_array)`, `VG_(HT_ResetIter)`, `VG_(HT_Next)`, `VG_(HT_remove_at_Iter)`, and `VG_(HT_destruct)`. `HT_Cmp_t` compares nodes when key equality is insufficient.

## Control Flow

Callers construct a table, allocate nodes separately, set the prefix fields, and add nodes. Lookup and removal use either the key alone or key plus comparator. Iteration must start with `HT_ResetIter`; `HT_Next` asserts if the table was modified since reset, except removal through `HT_remove_at_Iter` is specifically supported.

## Dependencies

It includes `pub_tool_basics.h` for names, words, and primitive types. Memory allocation is handled by the implementation, with table memory allocated by `VG_(calloc)` and freed by `VG_(free)` according to the comments.

## Integration Points

The table is a reusable storage primitive for signal bookkeeping, tool metadata, interning helpers, and other public modules that need keyed lookup with duplicate-key tolerance.

## Risks

The C-as-C++ node-prefix convention is easy to violate. Duplicate keys are allowed but usually undesirable. Comparators must not compare `next`, and padding in compared structs must be initialized or compared field-by-field. Modifying during iteration outside `HT_remove_at_Iter` can assert.

## Test and Build Signals

Signals include add, duplicate lookup ordering, generic comparator lookup/removal, iterator invalidation assertions, remove-at-iterator behavior, `HT_to_array` ownership, and collision/statistics tests.
