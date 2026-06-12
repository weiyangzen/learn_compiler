# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/__start_context.S

## Purpose

`__start_context.S` is the x86_64 trampoline used when a `makecontext`-created context function returns.

## Important APIs and Data Structures

Visible declarations include macros none detected, types or tagged layouts none detected, functions none detected, and assembly/public labels `__start_context`. Direct include inputs are `sysdep.h`.

## Control Flow

When a context function returns, the trampoline loads the saved successor context pointer; if present it transfers to `setcontext`, otherwise it exits the thread/process through libc's exit path.

## Dependencies

The assembly depends on the x86_64 calling convention, local assembler macros from `sysdep.h`, ELF symbol visibility directives, CFI annotations where present, and kernel syscall or process-start ABI rules encoded in the file.

## Integration Points

It integrates the x86_64 ABI with libc process startup or POSIX user-context APIs.

## Risks

This code is tightly coupled to register allocation, stack alignment, unwind metadata, errno conventions, and symbol aliasing. Instruction reordering can break ABI behavior without producing a compiler error.

## Test and Build Signals

Build signals are successful assembly and link for the target, expected hidden/public aliases in the symbol table, and no relocation surprises in shared builds. Runtime signals are focused ABI smoke tests for the entry point: context switch, clone/fork, startup, syscall error, or longjmp behavior as appropriate.
