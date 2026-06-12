# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/sysdep.h

## Purpose
Defines SPARC32 assembler entry, local-label, and syscall pseudo-op macros used by low-level libc assembly stubs.

## Important APIs/Data Structures
Symbols: `name`, `C_SYMBOL_NAME`, `__syscall_error. Key macros/constants: _LINUX_SPARC_SYSDEP_H=1`, `LOADSYSCALL`, `ENTRY`, `ENTRY_NOCFI`, `END_NOCFI`, `END`, `LOC`, `PSEUDO`, `PSEUDO_NOERRNO`, `PSEUDO_ERRVAL`, `PSEUDO_END`.

## Control Flow
Control flow is limited to compile-time inclusion or direct architecture helper execution described by the exported symbols.

## Dependencies
Includes `common/sysdep.h`. Depends on local `sysdep.h` assembler macros and hidden-symbol conventions.

## Integration Points
Integrated through the SPARC sysdeps build as an architecture-specific support component.

## Risks
Register offsets, stack bias, and frame sizes are ABI-sensitive; small changes can silently break unwinding, signal return, or context switching. Trap numbers and syscall error polarity must match the running SPARC Linux ABI.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros.
