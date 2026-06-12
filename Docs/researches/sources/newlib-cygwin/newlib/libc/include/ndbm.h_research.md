# Research: sources/newlib-cygwin/newlib/libc/include/ndbm.h

## Purpose
This header declares the traditional NDBM key/value database API and maps its database handle to a Berkeley DB-style forward declaration.

## Important APIs/data structures
It defines `datum` with `dptr` and `dsize`, forward-declares `struct __db`, typedefs `DB` and `DBM`, and declares `dbm_open`, `dbm_close`, `dbm_fetch`, `dbm_store`, `dbm_delete`, `dbm_firstkey`, `dbm_nextkey`, `dbm_error`, `dbm_clearerr`, `dbm_dirfno`, and `dbm_pagfno`. Flags include `DBM_RDONLY`, `DBM_INSERT`, and `DBM_REPLACE`.

## Control flow
There is a conventional include guard and C linkage block. The file maps `DBM_RDONLY` to `O_RDONLY` and declares `dbm_pagfno(a)` as unavailable through `DBM_PAGFNO_NOT_AVAILABLE`.

## Dependencies
It includes `<sys/types.h>` for `mode_t` and relies on open flags such as `O_RDONLY` from the broader system type/include environment.

## Integration points
Applications using legacy DBM APIs include this header; actual database operations are implemented elsewhere. The `DB` forward declaration ties this API to the underlying DB implementation.

## Risks
The `datum` structure uses `int dsize`, which can limit value sizes. The unavailable `dbm_pagfno` compatibility macro can surprise callers expecting a file descriptor.

## Test/build signals
Compile/link tests should open, store, fetch, iterate, and delete records. API compatibility tests should confirm `DBM_INSERT` rejects duplicate keys while `DBM_REPLACE` overwrites.
