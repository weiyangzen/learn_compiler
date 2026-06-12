# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/__syscall_error.c

## Purpose
Centralizes SPARC64 syscall error handling by storing the positive errno value into thread-local `errno` and returning `-1` to the wrapper caller.

## Important APIs/Data Structures
Symbols: `__syscall_error`.

## Control Flow
The helper receives a positive kernel errno, assigns it through `__set_errno`, and returns `-1` as the common failure value expected by syscall wrappers.

## Dependencies
Includes `errno.h`, `features.h`.

## Integration Points
Provides libc syscall ABI glue used by public functions and internal callers; hidden/weak aliases connect exported names to uClibc internals.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI.

## Test/Build Signals
Compile the C object with SPARC target headers and run ABI-level libc tests where available.
