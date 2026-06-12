# Research: sources/uclibc-ng/libc/sysdeps/linux/aarch64/bits/fcntl.h

## Purpose
defines architecture-specific open, fcntl, and file status constants.

## Important APIs/Data Structures
- Key macros/constants defined here include: `O_ACCMODE`, `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_CREAT`, `O_EXCL`, `O_NOCTTY`, `O_TRUNC`, `O_APPEND`, `O_NONBLOCK`, `O_NDELAY`, `O_SYNC`, `O_FSYNC`, `O_ASYNC`, `O_DIRECTORY`, `O_NOFOLLOW`, `O_CLOEXEC`, `O_DIRECT`.
- Direct include/build inputs visible in the file: `sys/types.h`, `bits/uio.h`, `bits/fcntl-linux.h`.

## Control Flow
- is mostly preprocessor-driven: consumers include it to obtain constants, structure layouts, or feature switches selected for this architecture
- Consumers do not execute this file directly; compile-time conditionals choose the definitions that downstream C and assembly code sees.

## Dependencies
- Direct includes or make includes: `sys/types.h`, `bits/uio.h`, `bits/fcntl-linux.h`.
- Local code calls or references helper APIs such as `readahead`, `sync_file_range`, `vmsplice`, `splice`, `tee`, `fallocate`, `__REDIRECT`, `fallocate64`.

## Integration Points
- Feeds the Linux `aarch64` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- Header constants and structure layouts are ABI: changing values or field order can break already-built applications and syscall translation.
- Preprocessor guards and feature-condition branches must match kernel and uClibc-ng configuration expectations across all supported build modes.

## Test/Build Signals
- Build signal: include the header through the public libc header path in a target build and verify no duplicate or missing definitions appear.
- Test signal: compile small ABI probes that validate constant values, structure sizes, and offsets against the target kernel headers expected by this tree.

