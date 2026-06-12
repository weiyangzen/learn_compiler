# Research: sources/uclibc-ng/libc/sysdeps/linux/c6x/clone.S

## Purpose
Implements the c6x `clone` wrapper, arranging child stack/function startup arguments around the kernel clone ABI.

## Important APIs / Data Structures
Key macros/constants: `__ASSEMBLY__`. Kernel syscall references: `clone`.

## Control Flow
The assembly validates `fn` and child stack inputs, lays out function and argument words on the child stack, traps to `clone`, calls the child function on the child path, and exits with its return value.

## Dependencies
Includes: `asm/errno.h`, `sys/syscall.h. Depends on Linux syscall numbers/semantics for clone`.

## Integration Points
Integrated as an architecture-specific support file in the c6x sysdeps directory; consumers rely on its macros or object code through libc build selection.

## Risks
The wrapper is thin over kernel ABI behavior, so argument width, stack alignment, and errno translation must be tested on the target architecture.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `c6x` target build. Runtime signal: syscall wrapper tests should cover success, negative errno, and architecture-specific argument counts. No source-local test harness is present in the listed file.
