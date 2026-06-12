# Research: sources/uclibc-ng/libc/pwd_grp/pwd_grp.c

## Purpose

`pwd_grp.c` is the multi-source implementation for passwd, group, and shadow database APIs. Thin wrappers define selector macros so this file emits parser helpers, reentrant readers, non-reentrant wrappers, group-list helpers, and output functions.

## Important APIs and Data Structures

Important APIs include `fgetpwent_r`, `fgetgrent_r`, `fgetspent_r`, `sgetspent_r`, `getpwent_r`, `getgrent_r`, `getspent_r`, `getpw`, `getgrouplist`, `initgroups`, `putpwent`, `putgrent`, `putspent`, `and hidden helpers __parsepwent`, `__parsegrent`, `__parsespent`, `__pgsreader`, `and __getgrouplist_internal. Data structures include struct passwd`, `struct group`, `struct spwd`, `static file streams for enumeration`, `and fixed __UCLIBC_*_BUFFER_SIZE__` buffers.

## Control Flow

Reentrant readers open the appropriate database file or use a caller stream, call `__pgsreader`, and return either a filled caller buffer or an errno-style result. Enumeration APIs keep static file streams protected by mutexes. Parser helpers split colon-separated records in place and store pointers into the caller buffer; group parsing builds an aligned member-pointer table inside the same buffer. Group-list helpers scan `/etc/group`, collect supplementary groups, and optionally call `setgroups`.

## Dependencies

Dependencies include `<pwd.h>`, `<grp.h>`, `optional <shadow.h>`, `<paths.h>`, `stdio`, `allocation`, `string parsing`, `bits/uClibc_mutex.h`, `and the shared parser conventions in this file. Shadow-related blocks depend on __UCLIBC_HAS_SHADOW__; some public functions depend on feature-test macros such as __USE_SVID`, `__USE_GNU`, `or __USE_BSD`.

## Integration Points

This file is the integration point for most libc password/group symbols and for wrapper files that instantiate lookup variants. It also serves `wordexp` tilde expansion and other libc code that needs user/group lookup.

## Risks

Risks include strict parsing differences from glibc, fixed buffer sizes, static non-reentrant storage, in-place mutation of database lines, and the group-member pointer table sharing the caller buffer. Shadow functions are gated, so feature mismatches can produce missing symbols.

## Test and Build Signals

Build signals are passwd/group builds with and without shadow support and feature-test macro coverage. Test signals should include malformed records, comments and whitespace, long lines, large group member lists, EOF behavior returning `ENOENT` from reentrant readers, static wrapper reuse, and put/read round trips.
