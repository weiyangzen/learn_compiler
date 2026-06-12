# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/pipe.S

## Purpose
Implements the architecture-specific `pipe` syscall wrapper, including SPARC register handling for the two returned file descriptors and libc error reporting.

## Important APIs/Data Structures
Symbols: `__pipe`, `__syscall_error`, `__pipe -> pipe`.

## Control Flow
The SPARC64 wrapper invokes the `pipe` trap, uses `__syscall_error` on carry-set failure, and writes the second descriptor through the user pointer on success before returning zero.

## Dependencies
Includes `sysdep.h`. Depends on local `sysdep.h` assembler macros and hidden-symbol conventions.

## Integration Points
Provides libc syscall ABI glue used by public functions and internal callers; hidden/weak aliases connect exported names to uClibc internals.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI.

## Test/Build Signals
Assemble/link the SPARC target objects with the configured cross toolchain. Runtime smoke tests should cover success and failing syscall paths to confirm errno mapping and return registers.
