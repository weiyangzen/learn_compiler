# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/clone.S

## Purpose
Implements the SPARC64 `__clone` wrapper and child trampoline that invokes the supplied function on the supplied child stack, then exits with the function return value.

## Important APIs/Data Structures
Symbols: `__clone`, `__clone -> clone. Key macros/constants: CLONE_VM=0x00000100`.

## Control Flow
The parent validates function and stack arguments, prepares child stack slots, calls `clone`, returns the child pid in the parent, and in the child enters `__thread_start` to call the requested function then `_exit`.

## Dependencies
Includes `asm/errno.h`, `asm/unistd.h`, `sysdep.h. Uses Linux syscall numbers __NR_clone. Depends on local sysdep.h` assembler macros and hidden-symbol conventions.

## Integration Points
Provides libc syscall ABI glue used by public functions and internal callers; hidden/weak aliases connect exported names to uClibc internals.

## Risks
Register offsets, stack bias, and frame sizes are ABI-sensitive; small changes can silently break unwinding, signal return, or context switching. Trap numbers and syscall error polarity must match the running SPARC Linux ABI.

## Test/Build Signals
Assemble/link the SPARC target objects with the configured cross toolchain. Runtime smoke tests should cover success and failing syscall paths to confirm errno mapping and return registers.
