# Research: sources/uclibc-ng/libc/sysdeps/linux/tile/vfork.S

## Purpose

`vfork.S` implements the Tile `vfork` process/thread creation wrapper.

## Important APIs and Data Structures

Visible declarations include macros `__ASSEMBLY__`, `types or tagged layouts none detected`, `functions none detected`, `and assembly/public labels __vfork`, `_END`, `vfork. Direct include inputs are sysdep.h`, `linux/sched.h`, `asm/signal.h`.

## Control Flow

The entry performs the `vfork` syscall, distinguishes error and parent/child returns using the architecture syscall convention, and preserves only the register state allowed by the vfork ABI.

## Dependencies

The assembly depends on the Tile calling convention, local assembler macros from `sysdep.h`, `linux/sched.h`, `asm/signal.h`, ELF symbol visibility directives, CFI annotations where present, and kernel syscall or process-start ABI rules encoded in the file.

## Integration Points

It connects public process/thread creation APIs to the Tile Linux syscall ABI and libc errno handling.

## Risks

Risks include stack alignment for child startup, TLS or parent_tid/child_tid argument placement, and errno detection. The vfork variant also depends on preserving the shared parent/child stack discipline until exec or exit.

## Test and Build Signals

Build signals are successful assembly and link for the target, expected hidden/public aliases in the symbol table, and no relocation surprises in shared builds. Runtime signals are focused ABI smoke tests for the entry point: context switch, clone/fork, startup, syscall error, or longjmp behavior as appropriate.
