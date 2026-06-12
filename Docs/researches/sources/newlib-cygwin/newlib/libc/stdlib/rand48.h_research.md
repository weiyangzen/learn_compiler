# Research: sources/newlib-cygwin/newlib/libc/stdlib/rand48.h

## Purpose
Provides private declarations and macros for rand48 implementation files.

## Important APIs/Data Structures
Declares `__dorand48(struct _reent *, unsigned short[3])`. Defines `__rand48_seed`, `__rand48_mult`, and `__rand48_add` as aliases to `_REENT_RAND48_*` fields for the local variable name `r`.

## Control Flow
No runtime control flow; it is a compile-time bridge from implementation files to `_reent` rand48 storage.

## Dependencies
Includes `<math.h>` and `<stdlib.h>`. Relies on constants such as `_RAND48_SEED_0` and `_RAND48_MULT_0` being supplied by `<sys/reent.h>`.

## Integration Points
Included by rand48 generator and seeding files. It centralizes state access so each implementation can use shared names.

## Risks
The macros assume the including function has a `struct _reent *r` parameter. Renaming that parameter without changing the macros breaks compilation or state access.

## Test/Build Signals
Compilation of every rand48 family file is the primary signal. Header guard and state macro checks should pass for both reentrant-only and public-wrapper builds.
