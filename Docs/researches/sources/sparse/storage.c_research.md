# Research: sources/sparse/storage.c

## Purpose
`storage.c` associates live pseudos with storage locations across basic block boundaries. It supports register-allocation preparation by creating shared storage objects for values that flow from parent blocks into child blocks.

## Important APIs/Data Structures
Exported APIs include `gather_storage()`, `lookup_storage()`, `add_storage()`, `free_storage()`, `show_storage()`, and `set_up_storage()`. The file uses allocator-backed `struct storage` and `struct storage_hash`, a fixed 64-bucket `storage_hash_table`, and `enum inout_enum` values `STOR_IN` and `STOR_OUT`.

## Control Flow
`set_up_storage()` first assigns storage for entry block arguments, then visits each basic block and calls `set_up_bb_storage()`. For every child need, parent output and child input storage are looked up, reused, combined, or newly allocated. `combine_storage()` redirects all users from one storage object to another. `gather_storage()` collects matching hash entries for a block and direction, sorts them, removes duplicates, and packs the list.

## Dependencies
The file depends on Sparse symbols, expressions, linear IR, storage declarations, pointer-list sorting, allocation macros, and hash helpers.

## Integration Points
It sits between flow/liveness analysis and backend storage or register assignment. `show_storage()` is diagnostic-facing, while `free_storage()` verifies that two different storage objects do not claim the same concrete storage for the same block/direction.

## Risks
The storage hash is small and collision-heavy by design, so correctness depends on exact comparisons after hashing. `combine_storage()` mutates user pointers in place and marks the source `REG_BAD`. Argument passing conventions are explicitly made up, so this is not a production ABI model.

## Test/Build Signals
Useful tests include branch joins with shared child needs, argument pseudos in entry needs, duplicate storage gathering, and `free_storage()` diagnostics for conflicting concrete storage assignments.
