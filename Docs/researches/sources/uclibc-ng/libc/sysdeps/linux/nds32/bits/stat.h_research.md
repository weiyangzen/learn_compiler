# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/bits/stat.h

## Purpose
Provides NDS32 Linux-specific `<bits/...>` ABI constants, types, or feature declarations included by public libc headers.

## Important APIs/Data Structures
The important surface includes macros/constants `_STAT_VER_LINUX_OLD`, `_STAT_VER_KERNEL`, `_STAT_VER_SVR4`, `_STAT_VER_LINUX`, `_STAT_VER`, `_MKNOD_VER_LINUX`, `_MKNOD_VER_SVR4`, `_MKNOD_VER`, `st_atime`, `st_mtime`, `and 23 more; structures stat`, `timespec`, `stat64`.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is self-contained apart from compiler and kernel definitions already in scope.

## Dependencies
the `nds32` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated through public libc headers that include architecture `<bits/...>` fragments; applications normally do not include it directly unless the guard permits it.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
