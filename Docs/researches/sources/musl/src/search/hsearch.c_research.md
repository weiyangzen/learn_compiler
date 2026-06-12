# Research: sources/musl/src/search/hsearch.c

## Purpose

Implements POSIX hsearch/hcreate/hdestroy and reentrant hsearch_r variants using an open-addressed hash table.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `keyhash()`, `resize()`, `hcreate()`, `hdestroy()`, `__hcreate_r()`, `__hdestroy_r()`, `__hsearch_r()`, `hcreate_r()`, `hdestroy_r()`, `hsearch_r()`.

Data structures declared or defined here include: `struct __tab`.

Important macros/constants in this file include: `_GNU_SOURCE`, `MINSIZE`, `MAXSIZE`.

## Control Flow

Creation allocates an internal table, lookup hashes the key and probes quadratically until an empty or matching slot appears, insertion stores the entry and resizes when load crosses the threshold, and destroy frees the backing table. Resize rehashes all live entries into a new power-of-two table and leaves the old table usable on allocation failure.

## Dependencies

Included headers: `<stdlib.h>`, `<string.h>`, `<search.h>`.

Runtime/library helpers referenced include: `calloc`, `free`, `strcmp`.

Behavior depends on weak aliases for public or compatibility symbols, errno/error propagation.

## Integration Points

Symbols such as `keyhash`, `resize`, `hcreate`, `hdestroy`, `__hcreate_r` integrate this file with the `<search.h>` API family, caller-provided comparison/free callbacks, and caller-owned root/table storage.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Callbacks run under caller ownership assumptions, so comparison/free functions, duplicate keys, and tree/table mutation have to preserve documented ownership.

## Test/Build Signals

- Build signal: `sources/musl/src/search/hsearch.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: hsearch/lsearch/tsearch operations handle insertion, duplicate lookup, deletion, traversal, callback order, allocation failure, and empty structures correctly.
