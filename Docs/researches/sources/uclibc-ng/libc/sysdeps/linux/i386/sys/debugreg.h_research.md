# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/sys/debugreg.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/sys/debugreg.h` defines i386 debug register indices and status/control bit masks for ptrace-style consumers. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `_SYS_DEBUGREG_H`, `DR_FIRSTADDR`, `DR_LASTADDR`, `DR_STATUS`, `DR_CONTROL`, `DR_TRAP0`, `DR_TRAP1`, `DR_TRAP2`, `DR_TRAP3`, `DR_STEP`, `DR_SWITCH`, `DR_CONTROL_SHIFT`, `DR_CONTROL_SIZE`, `DR_RW_EXECUTE`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

The file has no direct `#include` lines in this source, so its dependencies are the assembler or compiler context that includes it, the architecture ABI, and the surrounding uClibc build rules.

## Integration Points

It is a public `<sys/...>` architecture header used by applications, debuggers, core-dump tooling, or low-level code that needs Linux i386 ABI data structures.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
