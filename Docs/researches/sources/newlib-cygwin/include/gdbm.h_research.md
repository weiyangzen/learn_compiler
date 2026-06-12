# Research: sources/newlib-cygwin/include/gdbm.h

## Purpose
Declares a compatibility interface for GNU dbm database operations. It provides classic GDBM open/store/fetch/delete/iteration APIs and error code values.

## Important APIs/Data Structures
Open mode macros include `GDBM_READER`, `GDBM_WRITER`, `GDBM_WRCREAT`, and `GDBM_NEWDB`. Store modes are `GDBM_INSERT` and `GDBM_REPLACE`. `datum` carries `char *dptr` and `int dsize`; `GDBM_FILE` is an opaque pointer. Declared functions include open, close, fetch, store, delete, firstkey, nextkey, and reorganize. `gdbm_error` enumerates allocation, file, permission, item, and reorganize failures.

## Control Flow
Typical flow is open database, store/fetch/delete records using `datum`, iterate keys with first/next, optionally reorganize, then close.

## Dependencies
No headers are included and prototypes are K&R-style, preserving old compatibility.

## Integration Points
Used by legacy code expecting GDBM-compatible APIs or building against newlib-cygwin-provided headers.

## Risks
Unprototyped declarations weaken compile-time type checking. Ownership of returned `datum.dptr` is implementation-defined to callers familiar with GDBM. The opaque file type is only a placeholder shape.

## Test/Build Signals
Signals include successful legacy C builds, database create/read/update/delete tests, duplicate insert vs replace behavior, iteration tests, and error-code handling tests.
