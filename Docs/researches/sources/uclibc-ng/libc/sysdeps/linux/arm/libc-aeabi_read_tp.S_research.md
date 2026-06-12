# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/libc-aeabi_read_tp.S

## Purpose
Includes the ARM EABI thread-pointer reader implementation for libc, satisfying `__aeabi_read_tp` references from TLS and syscall support code.

## Important APIs / Data Structures
This file is primarily declarative: its important interface is the macro/type definitions consumed by neighboring libc headers or assembler sources.

## Control Flow
The file executes as a short architecture assembly routine: labels establish ABI-visible entry points, registers are moved to the kernel/libc ABI layout, and returns use branch or trap instructions rather than C epilogues.

## Dependencies
Includes: `ldso/ldso/arm/aeabi_read_tp.S`.

## Integration Points
Integrated as an architecture-specific support file in the arm sysdeps directory; consumers rely on its macros or object code through libc build selection.

## Risks
Main risk is architecture drift: compiler, kernel, or loader ABI changes can invalidate assumptions that are not checked on non-target hosts.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `arm` target build. No source-local test harness is present in the listed file.
