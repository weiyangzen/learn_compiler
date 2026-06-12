# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/sched_getcpu.S

## Purpose

`sched_getcpu.S` implements the x86_64 `sched_getcpu` fast path using the vgetcpu/vsyscall address when available.

## Important APIs and Data Structures

Visible declarations include macros `_ERRNO_H`, `VSYSCALL_ADDR_vgetcpu`, `types or tagged layouts none detected`, `functions none detected`, `and assembly/public labels sched_getcpu`, `_END. Direct include inputs are sysdep.h`, `tls.h`, `bits/errno.h`, `bits/kernel-features.h`.

## Control Flow

The code calls the fixed vgetcpu entry, returns the CPU number on success, and falls back to the normal error path if the fast call reports failure.

## Dependencies

The assembly depends on the x86_64 calling convention, local assembler macros from `sysdep.h`, `tls.h`, `bits/errno.h`, `bits/kernel-features.h`, ELF symbol visibility directives, CFI annotations where present, and kernel syscall or process-start ABI rules encoded in the file.

## Integration Points

It is used by libc wrappers that need raw syscall access on x86_64.

## Risks

This code is tightly coupled to register allocation, stack alignment, unwind metadata, errno conventions, and symbol aliasing. Instruction reordering can break ABI behavior without producing a compiler error.

## Test and Build Signals

Build signals are successful assembly and link for the target, expected hidden/public aliases in the symbol table, and no relocation surprises in shared builds. Runtime signals are focused ABI smoke tests for the entry point: context switch, clone/fork, startup, syscall error, or longjmp behavior as appropriate.
