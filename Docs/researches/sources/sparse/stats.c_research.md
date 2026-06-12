# Research: sources/sparse/stats.c

## Purpose
`stats.c` reports allocator usage statistics for Sparse when memory reporting is enabled.

## Important APIs/Data Structures
The exported APIs are `show_allocation_stats()` and `report_stats()`. `show_stats()` accepts a getter function that fills `struct allocator_stats`, prints one allocator line, and accumulates totals. `__DECLARE_ALLOCATOR(struct ptr_list, ptrlist)` supplies pointer-list stats.

## Control Flow
`report_stats()` checks `fmem_report`; if enabled, it calls `show_allocation_stats()`. The latter prints a header, gathers stats for tokens, identifiers, symbols, expressions, statements, scopes, basic blocks, instructions, pseudos, pseudo users, pointer lists, multijumps, asm rules/constraints, contexts, strings, and byte buffers, then prints totals.

## Dependencies
The file depends on `allocate.h`, `linearize.h`, and `storage.h` for allocator stats getters and data type declarations.

## Integration Points
Command-line clients such as `sparse.c` and `sparse-llvm.c` call `report_stats()` at process shutdown.

## Risks
Stats for storage and storage hashes are present but commented out, so register/storage allocation memory is omitted. Percent and average calculations guard division by zero with GNU `?:` syntax.

## Test/Build Signals
A useful signal is running a Sparse client with memory reporting enabled and verifying a formatted stats table on stderr. Build failures usually indicate a renamed allocator stats getter.
