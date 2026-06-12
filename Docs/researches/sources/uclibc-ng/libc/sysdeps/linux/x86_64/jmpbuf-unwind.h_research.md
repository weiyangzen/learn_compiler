# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/jmpbuf-unwind.h

## Purpose

`jmpbuf-unwind.h` gives the unwinder and cancellation code a way to decide whether a x86_64 jump buffer unwinds past a frame.

## Important APIs and Data Structures

Visible declarations include macros `_JMPBUF_UNWINDS`, `_JMPBUF_CFA_UNWINDS_ADJ`, `_JMPBUF_UNWINDS_ADJ`, `types or tagged layouts none detected`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are setjmp.h`, `jmpbuf-offsets.h`, `stdint.h`, `unwind.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the jump-buffer CFA and stack-boundary predicates visible to libc internals or applications; notable gates are `__WORDSIZE == 64`, `__UCLIBC_HAS_THREADS_NATIVE__`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `setjmp.h`, `jmpbuf-offsets.h`, `stdint.h`, `unwind.h. For public bits/ and sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

The stack comparison must match the architecture stack direction, pointer bias, and signal/cancellation expectations. Wrong predicates can skip cleanup handlers or run them when they should not run.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
