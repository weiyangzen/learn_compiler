# Research: sources/uclibc-ng/libc/sysdeps/linux/tile/bits/syscalls.h

## Purpose

`bits/syscalls.h` defines inline Tile syscall macros used behind `<sys/syscall.h>`.

## Important APIs and Data Structures

Visible declarations include macros `_BITS_SYSCALLS_H`, `INLINE_SYSCALL`, `INTERNAL_SYSCALL`, `INTERNAL_SYSCALL_NCS`, `INTERNAL_SYSCALL_DECL`, `INTERNAL_SYSCALL_ERROR_P`, `INTERNAL_SYSCALL_ERRNO`, `internal_syscall0`, `internal_syscall1`, `internal_syscall2`, `internal_syscall3`, `internal_syscall4`, `internal_syscall5`, `internal_syscall6`, `__SYSCALL_CLOBBERS`, `__SYSCALL_CLOBBER_DECLS`, `__SYSCALL_CLOBBER_OUTPUTS`, types or tagged layouts none detected, functions none detected, and assembly/public labels none detected. Direct include inputs are none detected.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the inline syscall argument loading, trap instructions, clobber lists, and error decoding visible to libc internals or applications; notable gates are `_BITS_SYSCALLS_H`, `_SYSCALL_H`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the Tile Linux ABI, compiler preprocessing, and local include inputs none detected. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng Tile sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Inline asm constraints must exactly match the compiler and kernel ABI. Wrong clobbers, register assignments, or error predicates can corrupt caller state or misreport syscall failures.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
