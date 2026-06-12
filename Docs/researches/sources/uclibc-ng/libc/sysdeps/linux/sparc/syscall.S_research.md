# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/syscall.S

## Purpose
Implements the variadic raw `syscall` entry point by shifting arguments into the SPARC syscall register convention and dispatching through the trap instruction.

## Important APIs/Data Structures
Symbols: `syscall`.

## Control Flow
The raw syscall number is moved to `%g1`, user arguments are shifted down into `%o0` and following output registers, the trap executes, and carry-set dispatches to `__syscall_error`.

## Dependencies
Includes `features.h`, `sys/syscall.h`.

## Integration Points
Provides libc syscall ABI glue used by public functions and internal callers; hidden/weak aliases connect exported names to uClibc internals.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI.

## Test/Build Signals
Assemble/link the SPARC target objects with the configured cross toolchain. Runtime smoke tests should cover success and failing syscall paths to confirm errno mapping and return registers.
