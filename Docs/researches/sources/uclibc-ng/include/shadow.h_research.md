# Research: sources/uclibc-ng/include/shadow.h

## Purpose

`shadow.h` exposes shadow-password database structures and functions for reading, searching, writing, and locking `/etc/shadow`-style records.

## Important APIs and Data Structures

The core structure is `struct spwd`, `with login name`, `encrypted password`, `aging fields`, `expiry`, `inactivity`, `and reserved flag. APIs include setspent`, `endspent`, `getspent`, `getspnam`, `sgetspent`, `fgetspent`, `putspent`, `reentrant _r variants under __USE_MISC`, `and lckpwdf/ulckpwdf. SHADOW aliases _PATH_SHADOW`.

## Control Flow

Callers iterate, parse strings/streams, look up names, or write shadow entries. Reentrant variants use caller-supplied buffers; lock functions serialize writers but are noted as unsuitable for multithreaded applications.

## Dependencies

Dependencies include `<features.h>`, `<paths.h>`, `<stdio.h> for FILE`, `and <stddef.h> for size_t`.

## Integration Points

It integrates with account management tools, authentication stacks, passwd utilities, and libc shadow database parsers.

## Risks

Risks include sensitive password data handling, non-reentrant classic APIs, buffer sizing for `_r` forms, cancellation around file I/O, and weak locking in threaded programs.

## Test and Build Signals

Signals include compile tests for classic and misc APIs, parser tests for valid/invalid shadow lines, and lock/unlock behavior on a writable test shadow file path.
