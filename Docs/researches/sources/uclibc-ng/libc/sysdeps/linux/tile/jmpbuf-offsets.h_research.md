# Research: sources/uclibc-ng/libc/sysdeps/linux/tile/jmpbuf-offsets.h

## Purpose

`jmpbuf-offsets.h` defines numeric slots for the Tile jump-buffer register save area.

## Important APIs and Data Structures

Visible declarations include macros `JB_R30`, `JB_R31`, `JB_R32`, `JB_R33`, `JB_R34`, `JB_R35`, `JB_R36`, `JB_R37`, `JB_R38`, `JB_R39`, `JB_R40`, `JB_R41`, `JB_R42`, `JB_R43`, `JB_R44`, `JB_R45`, `JB_R46`, `JB_R47`, and 13 more, types or tagged layouts none detected, functions none detected, and assembly/public labels none detected. Direct include inputs are none detected.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the jump-buffer slot offsets visible to libc internals or applications; notable gates are none detected. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the Tile Linux ABI, compiler preprocessing, and local include inputs none detected. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng Tile sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

These constants must stay synchronized with `setjmp.S`, `__longjmp.S`, `and bits/setjmp.h`; stale offsets can restore the wrong register without any compile-time type checking.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
