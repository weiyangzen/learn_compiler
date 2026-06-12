# Research: sources/uclibc-ng/libc/sysdeps/linux/csky/__longjmp.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/csky/__longjmp.S` implements CSKY-specific assembly entry points for `__longjmp`. It preserves the calling convention, register save/restore rules, and syscall or startup handoff expected by the uClibc Linux port.

## Important APIs and Data Structures

Assembly/syscall entry macros expose `__longjmp`.

## Control Flow

The assembly saves or restores callee-saved registers, stack pointer, program counter, and signal-mask-adjacent state according to the architecture jump-buffer layout. The longjmp path normalizes a zero return value and transfers control back to the saved continuation.

## Dependencies

Includes used by this file are `sysdep.h`.

As a CSKY sysdeps file, it depends on the CSKY register ABI, compiler predefined macros, and adjacent CSKY bits headers.

## Integration Points

The assembly object is linked into the CSKY libc/startup runtime and is called by generic libc code or by application startup paths.

Hidden libc annotations allow other libc objects to call the symbol without going through interposition paths.

## Risks

Register save/restore mistakes, stack alignment errors, or incorrect error-range checks can break the whole architecture port and are hard to diagnose from C tests alone.

Architecture-local constants must stay consistent with the compiler ABI and the Linux kernel port for that architecture.

## Test and Build Signals

Cross-build the CSKY uClibc port and verify compiler/assembler acceptance of the port-specific headers or assembly.

Run architecture smoke tests for startup, syscall error propagation, setjmp/longjmp, clone/vfork, or the specific entry point implemented here.
