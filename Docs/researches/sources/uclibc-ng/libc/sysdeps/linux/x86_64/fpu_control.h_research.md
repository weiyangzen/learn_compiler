# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/fpu_control.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/x86_64/fpu_control.h` supplies x86_64 architecture-specific libc ABI definitions or implementation glue.

## Important APIs and Data Structures

Visible declarations include macros `_FPU_CONTROL_H`, `_FPU_MASK_IM`, `_FPU_MASK_DM`, `_FPU_MASK_ZM`, `_FPU_MASK_OM`, `_FPU_MASK_UM`, `_FPU_MASK_PM`, `_FPU_EXTENDED`, `_FPU_DOUBLE`, `_FPU_SINGLE`, `_FPU_RC_NEAREST`, `_FPU_RC_DOWN`, `_FPU_RC_UP`, `_FPU_RC_ZERO`, `_FPU_RESERVED`, `_FPU_DEFAULT`, `_FPU_IEEE`, `_FPU_GETCW`, `and 1 more`, `types or tagged layouts none detected`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are features.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the architecture-specific declarations visible to libc internals or applications; notable gates are `_FPU_CONTROL_H`, `0`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `features.h`. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

The main risk is ABI drift at the libc/kernel boundary, especially structure size, register number, syscall argument, and feature macro mismatches.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
