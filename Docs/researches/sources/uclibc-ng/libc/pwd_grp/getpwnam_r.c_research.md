# Research: sources/uclibc-ng/libc/pwd_grp/getpwnam_r.c

## Purpose

`sources/uclibc-ng/libc/pwd_grp/getpwnam_r.c` instantiates the reentrant `getpwnam_r` lookup by defining a key type, parser, database pathname, and match expression for `pwd_grp.c`/`pwd_grp_internal.c`.

## Important APIs and Data Structures

The public API is `getpwnam_r`. Important data structures are the caller-provided result structure, caller buffer, result pointer, and the selected database record type. The macro `GETXXKEY_R_TEST` performs the file-specific key comparison.

## Control Flow

At runtime the generated function opens the selected database, reads records through `__pgsreader`, parses them into the caller result buffer, applies the key test, and returns `0` with `*result` set on success or an errno-style value on failure.

## Dependencies

Dependencies include `_PATH_PASSWD`, `_PATH_GROUP`, `or _PATH_SHADOW`, the relevant parser helper, stdio, and feature gates for shadow functions.

## Integration Points

This wrapper integrates the typed POSIX/GNU reentrant lookup API with the shared passwd/group/shadow scanner.

## Risks

Risks include caller buffer sizing, strict parser behavior, and incorrect match expressions. Return conventions differ from non-reentrant wrappers, so callers must check both the integer return and `*result`.

## Test and Build Signals

Build signals are symbol presence and successful compilation under shadow/no-shadow configurations. Tests should cover found, missing, malformed, ERANGE, and file-open failure cases.
