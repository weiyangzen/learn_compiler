# Research: sources/newlib-cygwin/newlib/libc/include/grp.h

## Purpose
This header declares group database structures and lookup/iteration APIs.

## Important APIs/data structures
It defines `struct group` with `gr_name`, `gr_passwd`, `gr_gid`, and `gr_mem`. It declares `getgrgid`, `getgrnam`, reentrant `getgrnam_r`/`getgrgid_r`, group iteration APIs `getgrent`, `setgrent`, `endgrent`, and BSD `initgroups` under feature gates. BSD-visible `_PATH_GROUP` is `/etc/group`.

## Control flow
No runtime logic exists in the header. Implementations query a group database and fill static or caller-provided storage.

## Dependencies
It includes `sys/cdefs.h`, `sys/types.h`, and conditionally `cygwin/grp.h`.

## Integration points
POSIX user/group utilities, permission checks, and login/session code use this API. Cygwin-specific builds can layer additional definitions.

## Risks
Non-reentrant functions may use static storage. Feature and Cygwin guards affect declaration availability, so portable code must check profiles.

## Test/build signals
Tests should cover lookup by name and gid, reentrant buffer sizing, iteration reset/end, and feature-profile compilation.
