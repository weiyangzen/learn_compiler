# Research: sources/uclibc-ng/libc/sysdeps/linux/nios2/bits/kernel_types.h

## Purpose
Provides Nios II Linux-specific `<bits/...>` ABI constants, types, or feature declarations included by public libc headers.

## Important APIs/Data Structures
The important surface includes macros/constants `__ASM_GENERIC_POSIX_TYPES_H; typedefs __kernel_dev_t`, `__kernel_ino_t`, `__kernel_mode_t`, `__kernel_nlink_t`, `__kernel_off_t`, `__kernel_pid_t`, `__kernel_ipc_pid_t`, `__kernel_uid_t`, and 22 more.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is self-contained apart from compiler and kernel definitions already in scope.

## Dependencies
the `nios2` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated through public libc headers that include architecture `<bits/...>` fragments; applications normally do not include it directly unless the guard permits it.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
