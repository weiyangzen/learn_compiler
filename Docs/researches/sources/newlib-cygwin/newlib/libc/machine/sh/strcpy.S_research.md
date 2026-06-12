# Research: sources/newlib-cygwin/newlib/libc/machine/sh/strcpy.S

## Purpose
Implements the SuperH machine version of `strcpy`, copying bytes until a null terminator with optimized aligned transfer paths where the ABI variant permits them.

## Important APIs/Data Structures
Exports assembly entry point(s) `strcpy`. The file uses ABI register aliases and local labels rather than C data structures; relevant conditionals include `SHmedia`, `SH5`, `little-endian conditional code`.

## Control Flow
Execution enters the exported libc routine, branches by architecture macro, then handles small or unaligned cases before falling into aligned loops. Return paths preserve the C library contract, with string routines returning the expected pointer or comparison value and `setjmp`/`longjmp` using ABI-specific saved register slots.

## Dependencies
Depends on `asm.h` for entry macros and on the SuperH assembler, register naming, branch-delay behavior, endian conditionals, and SHmedia/SHcompact instruction availability.

## Integration Points
Linked by the SH newlib machine directory as the architecture override for `strcpy`. The symbol must match the generic libc prototype and the machine ABI's `jmp_buf` or memory/string calling convention.

## Risks
The main risks are ABI layout drift, endian-specific comparison ordering, unaligned memory assumptions, delay-slot scheduling, and processor variants without the expected FPU or SHmedia instructions.

## Test/Build Signals
Build signals are successful assembly for the configured SH multilibs and absence of duplicate libc symbols. Runtime signals are libc memory/string conformance tests plus `setjmp`/`longjmp` register-preservation tests across optimization levels and endian variants.
