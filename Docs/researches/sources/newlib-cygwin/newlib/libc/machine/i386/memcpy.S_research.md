# Research: sources/newlib-cygwin/newlib/libc/machine/i386/memcpy.S

## Purpose
This i386 assembly file implements the machine-specific `memcpy` libc primitive for 32-bit x86 newlib targets.

## Important APIs/data structures
Exported API is `SYM(memcpy)`, with optional `.type` emitted through `SOTYPE_FUNCTION`. Register names and symbol prefixing come from `i386mach.h`; the code uses EAX for return values and ECX/ESI/EDI heavily for counted string instructions. It also has an `__iamcu__` register-argument path, so ABI-specific calling conventions are part of the file. `__OPTIMIZE_SIZE__` gates some longword alignment fast paths.

## Control flow
The routine copies forward from ESI to EDI, using alignment and `rep movsl` for longword blocks when size optimization is not forcing the short path, then copies residue bytes and returns the saved destination.

## Dependencies
It depends on GNU assembler i386 syntax and `i386mach.h` for `SYM`, register-prefix aliases, and function type decoration. Runtime behavior relies on the target ABI preserving/restoring the callee-saved registers pushed by the routine.

## Integration points
The file is added by the i386 machine Makefile fragment and provides the public libc symbol that higher-level newlib headers declare. It must coexist with generic libc tests and with any target configuration that chooses whether setjmp is supplied by the machine directory.

## Risks
Risks concentrate around direction-flag hygiene, overlap classification, byte signedness for comparison returns, zero-length handling, and maintaining distinct `__iamcu__` versus normal stack-argument paths. Incorrect register save/restore would corrupt callers outside the immediate function.

## Test/build signals
Build signals are successful preprocessing with `i386mach.h`, assembly under the selected i386 ABI, and exported `memcpy` symbol. Tests should cover zero lengths, unaligned buffers, boundary nulls, target byte at first/last positions, and overlap cases for memmove.
