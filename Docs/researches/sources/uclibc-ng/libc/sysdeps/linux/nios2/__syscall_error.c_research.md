# Research: sources/uclibc-ng/libc/sysdeps/linux/nios2/__syscall_error.c

## Purpose
Translates Nios II Linux kernel syscall error returns into libc `errno` and `-1` results.

## Important APIs/Data Structures
The important surface includes entry points or functions `__syscall_error`.

## Control Flow
C control enters through `__syscall_error`, prepares architecture-specific arguments or state, invokes helper macros/functions, and maps kernel or runtime failures to libc return conventions.

## Dependencies
direct includes `<errno.h>`, `<features.h>; the nios2` Linux kernel ABI and compiler predefined macros for that target; uClibc symbol macros such as weak aliases, hidden definitions, or syscall wrapper helpers when referenced.

## Integration Points
Integrated into libc symbol resolution through `__syscall_error`, with weak or hidden aliases controlling public versus internal names where present.

## Risks
Error mapping and global state updates must match Linux syscall semantics; edge cases often appear only under target execution or emulation.

## Test/Build Signals
Signals include cross-compilation, libc unit or ABI tests for the wrapper, and target/QEMU execution covering both success and errno paths.
