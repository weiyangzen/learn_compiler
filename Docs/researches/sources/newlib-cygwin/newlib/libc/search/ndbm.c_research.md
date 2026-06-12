# Research: sources/newlib-cygwin/newlib/libc/search/ndbm.c

## Purpose
Implements the classic ndbm API as a wrapper around the Berkeley hash DB backend.

## Important APIs/Data Structures
`dbm_open`, `dbm_close`, `dbm_fetch`, `dbm_firstkey`, `dbm_nextkey`, `dbm_delete`, `dbm_store`, `dbm_error`, `dbm_clearerr`, `dbm_dirfno`, `datum`, `DBM`, `DBT`, and `HASHINFO`.

## Control Flow
`dbm_open` appends the DBM suffix and opens a hash DB with fixed tuning. Fetch/store/delete convert between `datum` and `DBT` and call DB method pointers. Key iteration maps to DB `seq` operations. Error and fd helpers expose backend state.

## Dependencies
`ndbm.h`, `hash.h`, `db_local.h`, `errno`, path string routines, and `__hash_open`.

## Integration Points
Provides ndbm compatibility on top of the hash access method implemented by the search/hash files.

## Risks
Path construction uses `MAXPATHLEN` and suffix length checks. Returned data pointers are backend-owned and may be invalidated by subsequent operations. Store flags must map correctly to hash put semantics.

## Test/Build Signals
Tests should cover opening long names, fetch missing keys, insert/replace/no-overwrite store modes, delete, iteration order independence, error clearing, and file descriptor reporting.
