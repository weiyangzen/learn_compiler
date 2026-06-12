# Research: sources/uclibc-ng/libc/sysdeps/linux/common/sys/inotify.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/sys/inotify.h` is a common Linux uClibc header for inotify filesystem notification ABI. It publishes constants, types, prototypes, or architecture feature macros that other libc files include to match the kernel/user ABI.

## Important APIs and Data Structures

Public prototypes include `inotify_init`, `inotify_init1`, `inotify_add_watch`, `inotify_rm_watch`.

Data declarations cover structs `inotify_event`.

Important macros/constants include `IN_ACCESS`, `IN_MODIFY`, `IN_ATTRIB`, `IN_CLOSE_WRITE`, `IN_CLOSE_NOWRITE`, `IN_CLOSE`, `IN_OPEN`, `IN_MOVED_FROM`, `IN_MOVED_TO`, `IN_MOVE`, `IN_CREATE`, `IN_DELETE`, `IN_DELETE_SELF`, `IN_MOVE_SELF`.

## Control Flow

There is no runtime control flow. Preprocessor guards select declarations and constants for the active architecture/configuration, and including translation units consume those definitions during compilation.

## Dependencies

Includes used by this file are `stdint.h`, `bits/inotify.h`.

## Integration Points

This header is included by common Linux libc source or by installed user-facing headers, so its definitions must stay ABI-compatible with the Linux kernel and uClibc public headers.

## Risks

Header drift from the kernel ABI or from uClibc feature macros can break source compatibility or produce wrong structure sizes for applications.

## Test and Build Signals

Compile smoke tests that include the header with representative feature macros and check structure sizes/constants against kernel headers.
