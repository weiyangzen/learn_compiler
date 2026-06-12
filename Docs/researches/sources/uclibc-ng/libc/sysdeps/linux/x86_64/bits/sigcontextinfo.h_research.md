# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/bits/sigcontextinfo.h

## Purpose

`bits/sigcontextinfo.h` gives the x86_64 signal-dispatch code macros to find PC, frame, stack, and handler arguments.

## Important APIs and Data Structures

Visible declarations include macros `SIGCONTEXT`, `SIGCONTEXT_EXTRA_ARGS`, `GET_PC`, `GET_FRAME`, `GET_STACK`, `CALL_SIGHANDLER`, `types or tagged layouts ucontext`, functions none detected, and assembly/public labels none detected. Direct include inputs are none detected.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the signal-handler context access macros visible to libc internals or applications; notable gates are none detected. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs none detected. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

The macros assume exact signal frame layout and calling convention. Wrong extraction can invoke handlers with bad context or report the wrong faulting PC.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
