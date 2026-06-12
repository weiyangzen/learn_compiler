# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/clone.S

## Purpose

`clone.S` implements the x86_64 `clone` process/thread creation wrapper.

## Important APIs and Data Structures

Visible declarations include macros `_ERRNO_H`, `types or tagged layouts none detected`, `functions none detected`, `and assembly/public labels clone. Direct include inputs are features.h`, `bits/errno.h`, `sys/syscall.h`.

## Control Flow

The entry marshals libc arguments into the kernel clone syscall convention, traps into the kernel, checks the child-versus-parent return path, and branches to the child function or returns to the caller as required.

## Dependencies

The assembly depends on the x86_64 calling convention, local assembler macros from `features.h`, `bits/errno.h`, `sys/syscall.h`, ELF symbol visibility directives, CFI annotations where present, and kernel syscall or process-start ABI rules encoded in the file.

## Integration Points

It connects public process/thread creation APIs to the x86_64 Linux syscall ABI and libc errno handling.

## Risks

Risks include stack alignment for child startup, TLS or parent_tid/child_tid argument placement, and errno detection. The vfork variant also depends on preserving the shared parent/child stack discipline until exec or exit.

## Test and Build Signals

Build signals are successful assembly and link for the target, expected hidden/public aliases in the symbol table, and no relocation surprises in shared builds. Runtime signals are focused ABI smoke tests for the entry point: context switch, clone/fork, startup, syscall error, or longjmp behavior as appropriate.
