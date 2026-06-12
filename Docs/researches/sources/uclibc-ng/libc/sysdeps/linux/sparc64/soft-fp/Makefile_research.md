# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/Makefile

## Purpose
Acts as the directory makefile hook for the SPARC64 sysdeps subtree; this file is intentionally minimal while `Makefile.arch` carries the source lists.

## Important APIs/Data Structures
This file exposes no C-level data structure; its main API surface is the object/section fragment emitted into the architecture build.

## Control Flow
Make evaluates the source-list variables conditionally; context support is appended only when `UCLIBC_HAS_CONTEXT_FUNCS` is enabled.

## Dependencies
Has no explicit include dependency beyond the enclosing uClibc build rules and assembler/compiler defaults.

## Integration Points
Integrated as a subtree makefile; its value is mostly structural because object selection happens in adjacent architecture makefiles.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI.

## Test/Build Signals
Soft-fp/libm tests should include normal, zero, subnormal, infinity, and NaN cases. A configured uClibc build for SPARC64 is the primary signal; verify selected object lists when `UCLIBC_HAS_CONTEXT_FUNCS` toggles.
