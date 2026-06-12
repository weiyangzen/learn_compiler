# Research: sources/uclibc-ng/include/pwd.h

## Purpose

`pwd.h` exposes POSIX and GNU/SVID user database access APIs for `/etc/passwd`-style account records.

## Important APIs and Data Structures

The central structure is `struct passwd with name`, `password`, `uid`, `gid`, `GECOS`, `home directory`, `and shell fields. APIs include stream functions (setpwent`, `endpwent`, `getpwent)`, `lookup functions (getpwuid`, `getpwnam)`, `optional file functions (fgetpwent`, `putpwent)`, `reentrant _r variants`, `NSS_BUFLEN_PASSWD`, `and GNU getpw`.

## Control Flow

Callers either iterate the passwd database, search by uid/name, or use reentrant variants with caller-supplied buffers. Header control flow gates typedefs and optional APIs by feature macros.

## Dependencies

Dependencies include `<features.h>`, `<bits/types.h>`, `<stddef.h>`, `and conditionally <stdio.h> for FILE`.

## Integration Points

It integrates with login/session tools, UID-to-name resolution, libc NSS/passwd internals, and applications that need account metadata.

## Risks

Risks include non-reentrant static storage in classic APIs, cancellation points around file/database access, buffer sizing errors in `_r` calls, and feature-macro differences hiding expected declarations.

## Test and Build Signals

Signals are compiling under POSIX/SVID/GNU feature sets and tests for `getpwnam_r`/`getpwuid_r` with insufficient and sufficient buffers.
