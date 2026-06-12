# Research: sources/newlib-cygwin/newlib/libc/search/hcreate.c

## Purpose
Provides the non-reentrant SysV `hcreate`, `hsearch`, and `hdestroy` wrappers around a single static table.

## Important APIs/Data Structures
`hcreate`, `hsearch`, `hdestroy`, static `struct hsearch_data htab`.

## Control Flow
Each public function forwards to its `_r` counterpart using the static table and returns the `_r` result or found `ENTRY` pointer.

## Dependencies
`search.h`, `hcreate_r.c` declarations, and static process-global state.

## Integration Points
Exports traditional global hsearch APIs while sharing the implementation with reentrant hsearch functions.

## Risks
The static table is process-global and not thread-safe. `hsearch` ignores the boolean return from `hsearch_r` beyond the output pointer value.

## Test/Build Signals
Compiled above EL/IX level 1. Tests should cover create/search/enter/destroy cycles and interactions after destroy or duplicate create.
