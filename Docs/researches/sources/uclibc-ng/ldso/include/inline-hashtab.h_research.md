# Research: sources/uclibc-ng/ldso/include/inline-hashtab.h

## Purpose
Provides a compact inline open-addressed hash table implementation for loader-managed function descriptors and TLS descriptors.

## Important APIs/Data Structures
Defines `struct funcdesc_ht with entries`, `size`, `and n_elements. Provides higher_prime_number`, `htab_create`, `htab_delete`, `find_empty_slot_for_expand`, `htab_expand`, `and htab_find_slot`.

## Control Flow
Tables start at size 3, expand toward about 50 percent occupancy using prime sizes, and resolve collisions with double hashing. Insert lookup can expand the table and returns a slot pointer for caller-owned entry storage.

## Dependencies
Depends on `_dl_malloc`, `_dl_free`, `_dl_memset`, `and ARRAY_SIZE` being available from included loader context. Hash and equality behavior is supplied by caller function pointers.

## Integration Points
Included by TLS descriptor support and function descriptor architectures. It lets ldso deduplicate descriptor allocations and release them when modules unload.

## Risks
`htab_create` leaks the table struct if entry allocation fails because it returns NULL without freeing `ht`. `htab_expand` intentionally does not free old entries storage in one disabled block due to allocator-origin uncertainty, trading memory for safety. Callers must not assume deletion/tombstones are supported.

## Test/Build Signals
Runtime tests involving repeated TLS descriptor creation or FDPIC function descriptors should exercise insertion and expansion. Memory-pressure tests can reveal allocation-failure handling.
