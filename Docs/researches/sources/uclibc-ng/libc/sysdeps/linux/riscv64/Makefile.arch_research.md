# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv64/Makefile.arch

## Purpose
Connects this architecture directory to the uClibc-ng build by selecting architecture-specific object files, include paths, and make targets for the libc sysdeps layer. The fragment is small but high leverage: object-list omissions here silently remove architecture startup, syscall, or context support from the final library.

## Important APIs/Data Structures
Detected preprocessor definitions: None visible in this file. Make variables/targets touched: `CSRC-y`, `SSRC-y`, `CSRC-$(UCLIBC_HAS_CONTEXT_FUNCS)`, `SSRC-$(UCLIBC_HAS_CONTEXT_FUNCS)`.

## Control Flow
Make evaluation is declarative: architecture variables are assigned, object lists are filtered or appended, then the parent build includes these fragments when descending into the sysdeps tree.

## Dependencies
This file depends on libc errno machinery, parent uClibc-ng make recursion. Within the restricted source set, the closest peer dependencies are files from the same `riscv64` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Integrated by the parent uClibc-ng make system when building this architecture; changes alter which sysdeps objects enter libc and libc_nonshared archives.

## Risks
RISC-V 64-bit risks include LP64 register sizing, syscall error-range checks, atomic builtin availability, and keeping shared RISC-V headers synchronized with 64-bit ABI expectations.

## Test/Build Signals
Build an riscv64 uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Inspect verbose build output to confirm expected architecture objects are compiled and archived once.
