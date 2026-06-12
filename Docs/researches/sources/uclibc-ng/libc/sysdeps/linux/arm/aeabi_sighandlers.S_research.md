# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/aeabi_sighandlers.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arm/aeabi_sighandlers.S` provides the ARM EABI `aeabi_sighandlers` compatibility entry point for uClibc-ng on arm. The file is assembled into libc or startup/runtime objects where the ABI requires hand-written register, stack, syscall, or entry-sequence handling.

## Important APIs/Data Structures

- The file is intentionally small and contributes ABI/build metadata through its path, comments, include guards, or architecture selection rather than a large exported API surface.

## Control Flow

Control flow is ABI-shaped assembly: the exported entry arranges fixed registers or trampoline state, invokes the required kernel/runtime convention, and returns or traps according to that ABI contract.

## Dependencies

This file depends on architecture assembler syntax, register ABI, and uClibc symbol/hidden-alias macros.

## Integration Points

The object links into the arm libc/startup/sysdeps archive and is selected instead of generic C code where the ABI requires exact registers, stack shape, or entry naming.

## Risks

- Assembly code has little type checking; register naming, stack alignment, global pointer setup, and hidden-symbol calls must match the target ABI exactly.

## Test/Build Signals

- Cross-build uClibc for `arm` and ensure this file is compiled or installed only for the intended architecture path.
- Assembler/link tests should verify exported symbol names, hidden aliases, relocation model, and absence of unresolved syscall/error-handler symbols.
