# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/sys/debugreg.h

## Purpose

`sys/debugreg.h` publishes x86_64 hardware debug-register indices and bit masks.

## Important APIs and Data Structures

Visible declarations include macros `_SYS_DEBUGREG_H`, `DR_FIRSTADDR`, `DR_LASTADDR`, `DR_STATUS`, `DR_CONTROL`, `DR_TRAP0`, `DR_TRAP1`, `DR_TRAP2`, `DR_TRAP3`, `DR_STEP`, `DR_SWITCH`, `DR_CONTROL_SHIFT`, `DR_CONTROL_SIZE`, `DR_RW_EXECUTE`, `DR_RW_WRITE`, `DR_RW_READ`, `DR_LEN_1`, `DR_LEN_2`, `and 10 more`, `types or tagged layouts none detected`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are bits/wordsize.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the debug register numbers and control/status bit masks visible to libc internals or applications; notable gates are `_SYS_DEBUGREG_H`, `__WORDSIZE == 64`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `bits/wordsize.h`. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Wrong debug-register bit definitions break hardware breakpoints and single-step diagnostics used by debuggers.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
