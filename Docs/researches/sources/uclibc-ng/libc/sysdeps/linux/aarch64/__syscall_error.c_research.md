# Research: sources/uclibc-ng/libc/sysdeps/linux/aarch64/__syscall_error.c

## Purpose
implements architecture-specific syscall error normalization, translating kernel negative return values into libc errno state and a -1 result.

## Important APIs/Data Structures
- Functions and aliases detected in this file: `__syscall_error`.
- Direct include/build inputs visible in the file: `errno.h`, `features.h`.

## Control Flow
- loads syscall arguments according to the architecture calling convention, enters the kernel trap path, and branches to error handling when the return value denotes failure

## Dependencies
- Direct includes or make includes: `errno.h`, `features.h`.
- Error paths depend on libc errno storage and the architecture syscall-error convention.

## Integration Points
- Feeds the Linux `aarch64` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- The file is small, but its exported names and compatibility behavior are part of the libc ABI surface.

## Test/Build Signals
- Build signal: compile this translation unit for the target architecture and verify exported symbols match the expected libc ABI names.
- Test signal: run focused libc conformance checks around the public API or ABI data this file supplies.

