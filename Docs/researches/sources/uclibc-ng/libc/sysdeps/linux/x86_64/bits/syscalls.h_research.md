# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/bits/syscalls.h

## Purpose

`bits/syscalls.h` defines inline x86_64 syscall macros used behind `<sys/syscall.h>`.

## Important APIs and Data Structures

Visible declarations include macros `_BITS_SYSCALLS_H`, `DO_CALL`, `DOARGS_0`, `DOARGS_1`, `DOARGS_2`, `DOARGS_3`, `DOARGS_4`, `DOARGS_5`, `DOARGS_6`, `INTERNAL_SYSCALL_NCS`, `LOAD_ARGS_0`, `LOAD_REGS_0`, `ASM_ARGS_0`, `LOAD_ARGS_1`, `LOAD_REGS_1`, `ASM_ARGS_1`, `LOAD_ARGS_2`, `LOAD_REGS_2`, `and 13 more`, `types or tagged layouts none detected`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are errno.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the inline syscall argument loading, trap instructions, clobber lists, and error decoding visible to libc internals or applications; notable gates are `_BITS_SYSCALLS_H`, `_SYSCALL_H`, `__ASSEMBLER__`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `errno.h`. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Inline asm constraints must exactly match the compiler and kernel ABI. Wrong clobbers, register assignments, or error predicates can corrupt caller state or misreport syscall failures.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
