# Research: sources/uclibc-ng/libc/sysdeps/linux/tile/clone.S

## Purpose

`clone.S` implements the Tile `clone` process/thread creation wrapper.

## Important APIs and Data Structures

Visible declarations include macros `_ERRNO_H`, `FRAME_NEXT_LR`, `FRAME_SP`, `FRAME_R30`, `FRAME_R31`, `FRAME_R32`, `FRAME_SIZE`, `types or tagged layouts user_desc`, `functions none detected`, `and assembly/public labels __clone`, `_END`, `clone`, `libc`, `kernel. Direct include inputs are sysdep.h`, `bits/errno.h`, `asm/unistd.h`, `arch/abi.h`, `linux/sched.h`.

## Control Flow

The entry marshals libc arguments into the kernel clone syscall convention, traps into the kernel, checks the child-versus-parent return path, and branches to the child function or returns to the caller as required.

## Dependencies

The assembly depends on the Tile calling convention, local assembler macros from `sysdep.h`, `bits/errno.h`, `asm/unistd.h`, `arch/abi.h`, `linux/sched.h`, ELF symbol visibility directives, CFI annotations where present, and kernel syscall or process-start ABI rules encoded in the file.

## Integration Points

It connects public process/thread creation APIs to the Tile Linux syscall ABI and libc errno handling.

## Risks

Risks include stack alignment for child startup, TLS or parent_tid/child_tid argument placement, and errno detection. The vfork variant also depends on preserving the shared parent/child stack discipline until exec or exit.

## Test and Build Signals

Build signals are successful assembly and link for the target, expected hidden/public aliases in the symbol table, and no relocation surprises in shared builds. Runtime signals are focused ABI smoke tests for the entry point: context switch, clone/fork, startup, syscall error, or longjmp behavior as appropriate.
