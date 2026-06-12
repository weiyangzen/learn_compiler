# Research: sources/valgrind/coregrind/m_hashtable.c

## Purpose

`m_hashtable.c` implements Valgrind core's generic separately chained hash table for `VgHashNode` objects. It supplies construction, lookup, generic comparison lookup/removal, insertion, iteration, array conversion, statistics printing, and destruction, while leaving node allocation and payload ownership to callers.

## Important APIs/data structures

- `struct _VgHashTable` stores the prime-sized chain array, element count, iterator state, mutation safety flag, and a debug name.
- `CHAIN_NO(key,tbl)` maps a `UWord` key to a chain by modulo `n_chains`.
- `primes[]` is the fixed growth schedule, starting at 769 chains and ending at 402653189 chains.
- `VG_(HT_construct)(name)` allocates and initializes a table.
- `VG_(HT_add_node)(table, vnode)` prepends a caller-owned `VgHashNode` and resizes when elements exceed chains.
- `VG_(HT_lookup)` and `VG_(HT_remove)` operate by key only.
- `VG_(HT_gen_lookup)` and `VG_(HT_gen_remove)` also call an `HT_Cmp_t` comparator for keys with duplicate values.
- `VG_(HT_ResetIter)`, `VG_(HT_Next)`, and `VG_(HT_remove_at_Iter)` implement mutation-aware iteration.
- `VG_(HT_to_array)`, `VG_(HT_count_nodes)`, `VG_(HT_print_stats)`, and `VG_(HT_destruct)` provide utility and lifecycle operations.

## Control flow

Construction allocates the table header and zero-filled chain array. Insertions prepend to a chain, increment `n_elements`, optionally call `resize()`, and mark the iterator unsafe. `resize()` chooses the next larger prime, allocates a new chain array, walks every old chain, rehashes each existing node using the new modulus, frees the old chain array, and installs the new one.

Lookups walk only the selected chain. Removals maintain a pointer to the previous `next` field so unlinking works for head and interior nodes. Iteration starts from chain zero after `HT_ResetIter`, returns nodes in chain order, and asserts that ordinary add/remove calls have not modified the table since reset. `HT_remove_at_Iter` is the sanctioned in-iteration deletion path and rewinds iterator state enough for the next `HT_Next` call to continue correctly.

## Dependencies

The file depends on Valgrind core headers for basic types, public hashtable declarations, assertions, debug logging, libc helpers, message printing, and allocator wrappers. It uses `VG_(calloc)`, `VG_(malloc)`, `VG_(free)`, `vg_assert`, `VG_(debugLog)`, `VG_(message)`, and `VG_(memset)`.

## Integration points

Callers embed `VgHashNode` as the first or reachable field in their own payload nodes and manage payload allocation. The public API is declared by `pub_core_hashtable.h`. Debug output integrates with the core debug log and `Vg_DebugMsg` message channel, while destruction integrates with caller-provided node cleanup through `freenode_fn`.

## Risks

The table does not detect duplicate keys or duplicate elements on insertion. Iteration is intentionally invalidated by normal mutation and will assert if callers modify the table outside `HT_remove_at_Iter`. The hash is just key modulo chain count, so low-quality or clustered keys can create long chains. `HT_print_stats` is quadratic within each chain. The table never shrinks and stops growing once the largest prime is reached. Node lifetimes are external, so freeing or reusing nodes while still linked will corrupt the table.

## Test/build signals

Build coverage comes through `pub_core_hashtable.h` users. Useful tests insert enough nodes to force a resize, verify lookup/removal before and after resizing, exercise duplicate-key generic lookup/removal with a comparator, convert to an array with the expected count, remove during iteration with `HT_remove_at_Iter`, and destruct with a freenode callback. Debug builds should catch illegal mutation during iteration through the `iterOK` assertion.
