# Research: sources/newlib-cygwin/newlib/libc/search/hcreate_r.c

## Purpose
Implements reentrant SysV/XPG hash table creation, search, insertion, and destruction.

## Important APIs/Data Structures
`hcreate_r`, `hsearch_r`, `hdestroy_r`, `struct internal_entry`, SLIST bucket heads, `MIN_BUCKETS`, `MAX_BUCKETS`, and `__default_hash`.

## Control Flow
`hcreate_r` rejects already-initialized tables, clamps and rounds the bucket count to a power of two, allocates SLIST buckets, and initializes each. `hsearch_r` hashes the key, scans a bucket list, returns existing entries for matches, inserts new entries for `ENTER`, and returns null for misses. `hdestroy_r` frees the bucket array and clears the table pointer.

## Dependencies
`sys/queue.h`, `search.h`, `errno`, `malloc`, `free`, `strlen`, `strcmp`, and the default Berkeley hash function.

## Integration Points
Used by global wrappers in `hcreate.c` and directly by callers that manage `struct hsearch_data`.

## Risks
The disabled cleanup block means inserted `internal_entry` nodes are not freed by `hdestroy_r` in this source, which is a leak unless managed elsewhere. Keys are stored by pointer, not duplicated, so caller lifetime matters.

## Test/Build Signals
Tests should cover invalid double-create, size clamping/rounding, find misses, duplicate entries, many collisions, and leak behavior on destroy.
