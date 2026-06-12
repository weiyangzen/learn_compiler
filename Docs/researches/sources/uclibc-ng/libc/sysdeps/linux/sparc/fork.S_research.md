# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/fork.S

## Purpose
Implements the public `fork` family wrapper around the SPARC Linux process-creation syscall, translating carry-condition errors into libc `errno` returns and preserving the architecture-specific child/parent return convention.

## Important APIs/Data Structures
Symbols: `fork`, `fork ->__libc_fork`.

## Control Flow
The wrapper loads the syscall number, executes `ta 0x10`, branches on carry-clear for success, and otherwise calls `__errno_location`, stores the positive errno, and returns `-1`; success returns through `retl` with kernel-provided registers.

## Dependencies
Includes `features.h`, `sys/syscall.h. Uses Linux syscall numbers __NR_fork`.

## Integration Points
Provides libc syscall ABI glue used by public functions and internal callers; hidden/weak aliases connect exported names to uClibc internals.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI.

## Test/Build Signals
Assemble/link the SPARC target objects with the configured cross toolchain. Runtime smoke tests should cover success and failing syscall paths to confirm errno mapping and return registers.
