# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/pipe.S

## Purpose
Implements the architecture-specific `pipe` syscall wrapper, including SPARC register handling for the two returned file descriptors and libc error reporting.

## Important APIs/Data Structures
Symbols: `pipe`.

## Control Flow
The wrapper preserves the user array pointer, invokes `__NR_pipe`, stores returned descriptors into the caller buffer on success, and stores errno plus `-1` on carry-set failure.

## Dependencies
Includes `features.h`, `sys/syscall.h`, `asm/errno.h. Uses Linux syscall numbers __NR_pipe`.

## Integration Points
Provides libc syscall ABI glue used by public functions and internal callers; hidden/weak aliases connect exported names to uClibc internals.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI.

## Test/Build Signals
Assemble/link the SPARC target objects with the configured cross toolchain. Runtime smoke tests should cover success and failing syscall paths to confirm errno mapping and return registers.
