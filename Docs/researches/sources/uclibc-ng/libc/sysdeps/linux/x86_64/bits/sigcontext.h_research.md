# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/bits/sigcontext.h

## Purpose

`bits/sigcontext.h` defines x86_64 signal-frame machine context structures for general, x87, and SSE register state.

## Important APIs and Data Structures

Visible declarations include macros `_BITS_SIGCONTEXT_H`, `sigcontext_struct`, `types or tagged layouts _fpreg`, `_fpxreg`, `_xmmreg`, `_fpstate`, `sigcontext_struct`, `sigcontext`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are bits/wordsize.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the `sigcontext`, `_fpstate`, `_fpxreg`, `and _xmmreg layouts visible to libc internals or applications; notable gates are _BITS_SIGCONTEXT_H`, `!defined _SIGNAL_H && !defined _SYS_UCONTEXT_H`, `__WORDSIZE == 32`, `sigcontext_struct`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `bits/wordsize.h`. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

This is signal ABI state. Field order, reserved space, and floating-point layout must match the kernel signal frame or signal handlers and debuggers read wrong register state.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
