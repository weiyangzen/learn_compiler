# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/syscall.S

## Purpose

`syscall.S` implements a low-level x86_64 syscall entry wrapper.

## Important APIs and Data Structures

Visible declarations include macros none detected, types or tagged layouts none detected, functions none detected, and assembly/public labels `syscall`. Direct include inputs are none detected.

## Control Flow

The wrapper moves the syscall number and arguments into the kernel-prescribed registers, executes the architecture trap instruction, and converts kernel error indications into libc errno behavior.

## Dependencies

The assembly depends on the x86_64 calling convention, local assembler macros from none detected, ELF symbol visibility directives, CFI annotations where present, and kernel syscall or process-start ABI rules encoded in the file.

## Integration Points

It is used by libc wrappers that need raw syscall access on x86_64.

## Risks

This code is tightly coupled to register allocation, stack alignment, unwind metadata, errno conventions, and symbol aliasing. Instruction reordering can break ABI behavior without producing a compiler error.

## Test and Build Signals

Build signals are successful assembly and link for the target, expected hidden/public aliases in the symbol table, and no relocation surprises in shared builds. Runtime signals are focused ABI smoke tests for the entry point: context switch, clone/fork, startup, syscall error, or longjmp behavior as appropriate.
