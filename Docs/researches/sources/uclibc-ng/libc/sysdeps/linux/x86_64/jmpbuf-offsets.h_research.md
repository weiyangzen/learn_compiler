# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/jmpbuf-offsets.h

## Purpose

`jmpbuf-offsets.h` defines numeric slots for the x86_64 jump-buffer register save area.

## Important APIs and Data Structures

Visible declarations include macros `JB_RBX`, `JB_RBP`, `JB_R12`, `JB_R13`, `JB_R14`, `JB_R15`, `JB_RSP`, `JB_PC`, `JB_SIZE`, `JB_BX`, `JB_SI`, `JB_DI`, `JB_BP`, `JB_SP`, `types or tagged layouts none detected`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are bits/wordsize.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the jump-buffer slot offsets visible to libc internals or applications; notable gates are `__WORDSIZE == 64`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `bits/wordsize.h`. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

These constants must stay synchronized with `setjmp.S`, `__longjmp.S`, `and bits/setjmp.h`; stale offsets can restore the wrong register without any compile-time type checking.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
