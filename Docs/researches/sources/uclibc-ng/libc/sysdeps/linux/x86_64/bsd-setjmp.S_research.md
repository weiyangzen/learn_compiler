# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/bsd-setjmp.S

## Purpose

`bsd-setjmp.S` supplies the BSD-flavored x86_64 `setjmp` entry point variant, differing mainly in signal-mask saving policy.

## Important APIs and Data Structures

Visible declarations include macros none detected, types or tagged layouts none detected, functions none detected, and assembly/public labels `setjmp`. Direct include inputs are none detected.

## Control Flow

The assembly follows the architecture calling convention: save paths store preserved registers and the resume address into the jump buffer, while restore paths reload the buffer, normalize a zero return value to one, and branch back to the saved program counter.

## Dependencies

The assembly depends on the x86_64 calling convention, local assembler macros from none detected, ELF symbol visibility directives, CFI annotations where present, and kernel syscall or process-start ABI rules encoded in the file.

## Integration Points

It is consumed by libc `setjmp`/`longjmp` APIs and must match the offsets in the adjacent `jmpbuf-offsets.h` and public `bits/setjmp.h` layout.

## Risks

Risks include stale jump-buffer offsets, missed callee-saved registers, incorrect signal-mask variant behavior, and unwind metadata that does not describe the non-local branch.

## Test and Build Signals

Build signals are successful assembly and link for the target, expected hidden/public aliases in the symbol table, and no relocation surprises in shared builds. Runtime signals are focused ABI smoke tests for the entry point: context switch, clone/fork, startup, syscall error, or longjmp behavior as appropriate.
