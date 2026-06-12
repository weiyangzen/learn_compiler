# Research: sources/uclibc-ng/libc/sysdeps/linux/common/sys/fanotify.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/sys/fanotify.h` is a common Linux uClibc header for fanotify filesystem notification ABI. It publishes constants, types, prototypes, or architecture feature macros that other libc files include to match the kernel/user ABI.

## Important APIs and Data Structures

Public prototypes include `fanotify_init`, `fanotify_mark`.

Data declarations cover structs `fanotify_event_metadata`, `fanotify_event_info_header`, `fanotify_event_info_fid`, `fanotify_response`.

Important macros/constants include `FAN_ACCESS`, `FAN_MODIFY`, `FAN_CLOSE_WRITE`, `FAN_CLOSE_NOWRITE`, `FAN_OPEN`, `FAN_Q_OVERFLOW`, `FAN_OPEN_PERM`, `FAN_ACCESS_PERM`, `FAN_ONDIR`, `FAN_EVENT_ON_CHILD`, `FAN_CLOSE`, `FAN_CLOEXEC`, `FAN_NONBLOCK`, `FAN_CLASS_NOTIF`.

## Control Flow

There is no runtime control flow. Preprocessor guards select declarations and constants for the active architecture/configuration, and including translation units consume those definitions during compilation.

## Dependencies

Includes used by this file are `linux/types.h`, `stdint.h`, `sys/statfs.h`.

## Integration Points

This header is included by common Linux libc source or by installed user-facing headers, so its definitions must stay ABI-compatible with the Linux kernel and uClibc public headers.

## Risks

Header drift from the kernel ABI or from uClibc feature macros can break source compatibility or produce wrong structure sizes for applications.

## Test and Build Signals

Compile smoke tests that include the header with representative feature macros and check structure sizes/constants against kernel headers.
