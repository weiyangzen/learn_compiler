# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/crt1.S

## Purpose
Defines the ELF process entry point for this SPARC ABI and transfers startup state to `__uClibc_main with main`, `_init`, `_fini`, `argc`, `argv`, and stack-end information arranged according to the calling convention.

## Important APIs/Data Structures
Symbols: `_start`, `main`, `__data_start`.

## Control Flow
Control starts at `_start`, computes GOT-relative addresses when needed, reads process arguments from the initial stack, aligns the stack, and calls `__uClibc_main`; the local `__uClibc_main_stub` is only a link-time guard.

## Dependencies
Includes `features.h`, `sysdep.h. Depends on local sysdep.h` assembler macros and hidden-symbol conventions.

## Integration Points
Linked into program startup objects (`crt1.o`, `crti.o`, `crtn.o`) and ordered by the compiler driver around user objects and libc initialization/finalization code.

## Risks
Register offsets, stack bias, and frame sizes are ABI-sensitive; small changes can silently break unwinding, signal return, or context switching. Trap numbers and syscall error polarity must match the running SPARC Linux ABI.

## Test/Build Signals
Assemble/link the SPARC target objects with the configured cross toolchain.
