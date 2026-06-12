# Research: sources/newlib-cygwin/newlib/libc/search/hash_bigkey.c

## Purpose
Handles Berkeley hash database key/data pairs too large to fit on a single bucket page.

## Important APIs/Data Structures
`__big_insert`, `__big_delete`, `__find_bigpair`, `__find_last_page`, `__big_return`, `__big_keydata`, `__big_split`, `collect_key`, and `collect_data`.

## Control Flow
Insertion splits a large key/data pair across overflow pages using page tags for partial/full key and data states. Lookup and return paths walk overflow chains and collect key/data into temporary buffers. Delete frees the overflow chain. Split logic redistributes big pairs when a bucket split crosses chains.

## Dependencies
`hash.h`, `page.h`, `extern.h`, `DBT`, overflow page helpers, buffer cache helpers, allocation, string/memory routines, and assertions.

## Integration Points
Called by `hash_access` and page split code whenever a key/data pair exceeds normal page capacity.

## Risks
Large-record page state is complex; corrupt flags or offsets can make chain traversal loop or read invalid memory. Temporary buffers must grow accurately and remain valid until caller consumes returned DBTs.

## Test/Build Signals
Build signal is hash helper linkage. Tests should insert, fetch, delete, and split keys/data much larger than `BSIZE`, including cases where only key, only data, or both span pages.
