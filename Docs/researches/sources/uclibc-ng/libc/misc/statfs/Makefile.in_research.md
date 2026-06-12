# Research: sources/uclibc-ng/libc/misc/statfs/Makefile.in

## Purpose

`Makefile.in declares the statvfs`, `fstatvfs`, and 64-bit filesystem-stat source files for libc.

## Important APIs and Data Structures

Important variables include `CSRC-y := statvfs.c fstatvfs.c`, `automatic *64.c expansion`, `CSRC-$(UCLIBC_LINUX_SPECIFIC) for fstatfs64.c and statfs64.c`, `MISC_STATFS_OBJ`, `libc-y`, `and libc-nomulti-y entries for statvfs64.o and fstatvfs64.o`.

## Control Flow

The build list starts with vfs functions, adds their 64-bit variants, conditionally adds Linux-specific statfs64 wrappers, maps sources to objects, and installs a clean rule for object artifacts.

## Dependencies

It depends on top-level make variables such as `UCLIBC_LINUX_SPECIFIC`, `libc-y`, `libc-nomulti-y`, `and $(do_rm)`.

## Integration Points

This file controls whether the libc exposes Linux-specific `statfs64`/`fstatfs64` objects and ensures 64-bit vfs objects are available even in non-multi builds.

## Risks

The conditional source list is easy to misconfigure: disabling Linux-specific support changes which 64-bit statfs entry points are built, while the vfs64 objects remain forced into `libc-nomulti-y`.

## Test/Build Signals

Build signals include object presence matching `UCLIBC_LINUX_SPECIFIC and clean removal of *.o`, `*.os`, `and *.oS` files.
