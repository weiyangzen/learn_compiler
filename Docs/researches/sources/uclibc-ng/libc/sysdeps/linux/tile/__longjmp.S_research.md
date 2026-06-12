# Research: sources/uclibc-ng/libc/sysdeps/linux/tile/__longjmp.S

## Purpose

`__longjmp.S` implements part of the Tile non-local jump ABI, saving or restoring callee-saved registers, stack state, and return program counter state.

## Important APIs and Data Structures

Visible declarations include macros `RETURN_PL`, `RESTORE`, `types or tagged layouts none detected`, `functions none detected`, `and assembly/public labels __longjmp. Direct include inputs are sysdep.h`, `jmpbuf-offsets.h`, `arch/spr_def.h`.

## Control Flow

The assembly follows the architecture calling convention: save paths store preserved registers and the resume address into the jump buffer, while restore paths reload the buffer, normalize a zero return value to one, and branch back to the saved program counter.

## Dependencies

The assembly depends on the Tile calling convention, local assembler macros from `sysdep.h`, `jmpbuf-offsets.h`, `arch/spr_def.h`, ELF symbol visibility directives, CFI annotations where present, and kernel syscall or process-start ABI rules encoded in the file.

## Integration Points

It is consumed by libc `setjmp`/`longjmp` APIs and must match the offsets in the adjacent `jmpbuf-offsets.h` and public `bits/setjmp.h` layout.

## Risks

Risks include stale jump-buffer offsets, missed callee-saved registers, incorrect signal-mask variant behavior, and unwind metadata that does not describe the non-local branch.

## Test and Build Signals

Build signals are successful assembly and link for the target, expected hidden/public aliases in the symbol table, and no relocation surprises in shared builds. Runtime signals are focused ABI smoke tests for the entry point: context switch, clone/fork, startup, syscall error, or longjmp behavior as appropriate.
