# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/Makefile.inc

## Purpose
Lists RISC-V machine sources that override or supplement generic libc routines.

## Important APIs/Data Structures
The file contributes `ffs.c`, `ieeefp.c`, vector-capable memory routines, scalar memory/string routines, `setjmp.S`, `strcmp.S`, `rv_string.h` consumers, and support headers through `libc_a_SOURCES`.

## Control Flow
No runtime flow; it is a build manifest for the RISC-V machine directory.

## Dependencies
Depends on build-system `%D%` expansion and the compiler selecting code paths inside each source by RISC-V feature macros.

## Integration Points
Integrates RISC-V-specific string/memory/fenv/setjmp implementations into libc.

## Risks
Risk is source-list mismatch with conditional implementations: C wrapper files and assembly files are designed to avoid duplicate symbols under feature macros.

## Test/Build Signals
Build signal is a RISC-V libc archive with all listed sources compiled under representative scalar, vector, size-optimized, RV32, and RV64 configurations.
