# Research: sources/newlib-cygwin/newlib/libc/search/hash.c

## Purpose
Implements the top-level Berkeley extensible hash database access method and DB method table.

## Important APIs/Data Structures
`__hash_open`, `hash_close`, `hash_fd`, `hash_get`, `hash_put`, `hash_delete`, `hash_seq`, `hash_sync`, `hash_access`, `init_hash`, `init_htab`, and `HTAB`/`DB`.

## Control Flow
`__hash_open` validates flags, opens or initializes backing files, reads/swaps/verifies hash headers, allocates segments and buffers, and returns a `DB` with method pointers. Access methods hash keys to buckets, fetch pages, handle get/put/delete/sequence actions, expand the table when fill factor is exceeded, and flush metadata/pages on sync or close.

## Dependencies
`db_local.h`, `hash.h`, `page.h`, `extern.h`, reentrant stat wrappers, file I/O, allocation, errno, and byte-order support.

## Integration Points
Core backend for Berkeley DB hash access and for `ndbm.c`; collaborates with page, buffer, big-key, hash-function, and log2 helper files.

## Risks
On-disk compatibility depends on magic/version/hash checks and endian conversion. Error paths must preserve errno while closing/freeing partial state. Fill-factor expansion and sequential cursor state are sensitive to concurrent mutation and large records.

## Test/Build Signals
Build signals include EL/IX level 2 inclusion, large-file stat conditionals, and successful linkage with all hash helper objects. Tests should cover create/open existing DBs, read-only errors, put/get/delete, no-overwrite, sync/close, sequence traversal, and corrupted header rejection.
