# Research: sources/uclibc-ng/libc/misc/search/_hsearch_r.c

## Purpose

`_hsearch_r.c is the shared implementation for reentrant POSIX/GNU hash-table functions selected by L_hcreate_r`, `L_hdestroy_r`, `and L_hsearch_r` wrapper files.

## Important APIs and Data Structures

Important APIs are `hcreate_r`, `hdestroy_r`, `and hsearch_r. The key internal data structure is _ENTRY`, `which stores a nonzero used hash marker and the public ENTRY key/data pair inside struct hsearch_data's table. The implementation also uses ACTION values FIND and ENTER`.

## Control Flow

`hcreate_r` validates the caller-supplied table descriptor, rounds the requested size up to an odd prime, initializes `size` and `filled`, and allocates a zeroed table with one extra slot. `hsearch_r` hashes the NUL-terminated key, probes with double hashing, compares cached hash markers before `strcmp`, returns an existing entry, inserts into an empty bucket on `ENTER`, or reports `ESRCH`/`ENOMEM`. `hdestroy_r` frees the table and clears the pointer.

## Dependencies

It depends on `<search.h> for ENTRY`, `ACTION`, `and struct hsearch_data; <stdlib.h> for allocation; <string.h> for strlen/strcmp; <errno.h> and __set_errno`; and uClibc hidden-symbol macros.

## Integration Points

The implementation is included by `hcreate_r.c`, `hdestroy_r.c`, `and hsearch_r.c`, `and is used by the non-reentrant hsearch.c wrapper through a global struct hsearch_data`.

## Risks

Risks include no explicit null-check for `item.key` in `hsearch_r`, table-size overflow or very slow prime search for extreme `nel`, and caller ownership of key/data pointers. The open-addressed table never deletes individual entries, so filled tables remain full until destroyed.

## Test/Build Signals

Build signals are separate objects for all three `L_*` wrappers. Test signals include creation/destruction, duplicate lookup, insertion until full, missing-key `FIND`, collision-heavy key sets, and invalid `htab` handling.
