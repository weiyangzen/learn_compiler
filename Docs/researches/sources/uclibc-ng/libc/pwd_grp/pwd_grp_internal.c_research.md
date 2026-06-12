# Research: sources/uclibc-ng/libc/pwd_grp/pwd_grp_internal.c

## Purpose

`pwd_grp_internal.c` is a macro template for key-based passwd, group, and shadow lookup functions. Wrapper files define the entity type, parser, key type, pathname, and match expression before including this file.

## Important APIs and Data Structures

Important generated APIs are the `_r lookup functions such as getpwnam_r`, `getpwuid_r`, `getgrnam_r`, `getgrgid_r`, `and getspnam_r`, `plus non-reentrant wrappers such as getpwnam and getgrnam when GETXXKEY_FUNC is defined. The template uses macros like GETXXKEY_R_FUNC`, `GETXXKEY_R_TEST`, `DO_GETXXKEY_R_PATHNAME`, `GETXXKEY_ENTTYPE`, `and GETXXKEY_BUFLEN`.

## Control Flow

For reentrant lookups, the generated function opens the configured database file, marks stdio locking as caller-managed, repeatedly calls `__pgsreader` with the selected parser, applies the key test, and returns either the filled result or an errno-style status. For non-reentrant lookups, it lazily allocates a static buffer and delegates to the corresponding `_r` function.

## Dependencies

Dependencies are supplied by the including wrapper and `pwd_grp.c: parser helpers`, `<pwd.h>`, `<grp.h>`, `optional <shadow.h>`, `_PATH_PASSWD`, `_PATH_GROUP`, `_PATH_SHADOW`, `__uc_malloc`, and stdio.

## Integration Points

This template integrates many small API wrappers with one consistent lookup implementation, reducing duplicated passwd/group/shadow scanning logic.

## Risks

Risks are macro contract errors and static-buffer behavior in non-reentrant variants. If a wrapper supplies the wrong key type, match expression, buffer size, or path, the generated symbol can compile but search the wrong database or compare incorrectly.

## Test and Build Signals

Build signals are successful compilation of every wrapper that includes the template and symbol checks for each generated lookup. Tests should cover found, not found, file-open failure, malformed records, long records, and concurrent use of reentrant versus non-reentrant APIs.
