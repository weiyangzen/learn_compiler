# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/syscall-eabi.S

## Purpose
Provides the variadic/raw `syscall` entry point for arm, marshalling arguments into the architecture syscall convention and normalizing errno returns.

## Important APIs / Data Structures
This file is primarily declarative: its important interface is the macro/type definitions consumed by neighboring libc headers or assembler sources.

## Control Flow
The wrapper pulls the syscall number and variable arguments from the C calling convention, moves them into kernel-prescribed registers, traps, then converts negative kernel error returns into `errno` and `-1`.

## Dependencies
Includes: `features.h`, `bits/arm_asm.h`, `bits/arm_bx.h`.

## Integration Points
Integrated as an architecture-specific support file in the arm sysdeps directory; consumers rely on its macros or object code through libc build selection.

## Risks
Syscall register ordering and negative-error detection are ABI-critical; a one-register mismatch can silently corrupt every wrapper using these macros.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `arm` target build. Runtime signal: syscall wrapper tests should cover success, negative errno, and architecture-specific argument counts. No source-local test harness is present in the listed file.
