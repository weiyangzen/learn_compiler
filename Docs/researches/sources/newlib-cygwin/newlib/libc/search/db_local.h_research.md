# Research: sources/newlib-cygwin/newlib/libc/search/db_local.h

## Purpose
Defines the Berkeley DB-style local database API types, constants, byte-swap helpers, and private open prototypes used by hash/ndbm code.

## Important APIs/Data Structures
`DBT`, `DB`, `DBTYPE`, `BTREEINFO`, `HASHINFO`, `RECNOINFO`, return codes, routine flags, `dbopen`, `__hash_open`, and endian swap macros.

## Control Flow
As a header, it provides declarations rather than runtime flow; private prototypes are exposed only when `__DBINTERFACE_PRIVATE` is defined.

## Dependencies
`sys/types.h`, `sys/cdefs.h`, `sys/config.h`, `limits.h`, and Berkeley DB hash source files.

## Integration Points
Forms the ABI contract between `hash.c`, `ndbm.c`, and callers using DB-style access methods.

## Risks
Flag values intentionally share the `open` flags word and occupy high bits, so portability depends on target `int` width. Byte-swap macros are low-level and assume object sizes and alignment compatible with direct casts.

## Test/Build Signals
Build signals are successful compilation of hash DB users on each target endian and word size. Tests should verify DBT sizing, open flags, and byte-order compatibility with on-disk hash files.
