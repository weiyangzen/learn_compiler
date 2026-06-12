# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/__syscall_error.c

## Purpose
Implements the shared negative-errno translation path used by syscall wrappers: convert kernel negative return values into `errno` and return the libc failure sentinel. This file is a powerpc syscall error component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: None visible in this file. Direct includes: `errno.h`, `features.h. Callable symbols or assembly labels: __syscall_error`.

## Control Flow
The helper receives a negative errno value, stores its positive form through libc errno machinery, and returns -1 so callers match POSIX syscall wrapper behavior.

## Dependencies
This file depends on direct includes listed above, libc errno machinery. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Targets branches from architecture syscall stubs and inline PSEUDO wrappers when kernel returns encode a failure.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals. Syscall wrappers are sensitive to register order, negative errno ranges, and clobber lists.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Run syscall wrapper tests under the target emulator or hardware, including both successful calls and forced errno paths.
