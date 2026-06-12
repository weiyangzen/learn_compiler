# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/bits/kernel_types.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/bits/kernel_types.h` defines private kernel ABI typedefs while using kernel-compatible include guards to avoid collisions with Linux headers. It is scoped to the `ia64` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `_ASM_IA64_POSIX_TYPES_H. Important structures include anonymous struct. Typedefs include typedef unsigned long __kernel_ino_t`, `typedef unsigned int __kernel_mode_t`, `typedef unsigned int __kernel_nlink_t`, `typedef long __kernel_off_t`, `typedef long long __kernel_loff_t`, `typedef int __kernel_pid_t`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

The file has no direct `#include` lines in this source, so its dependencies are the assembler or compiler context that includes it, the architecture ABI, and the surrounding uClibc build rules.

## Integration Points

It is consumed indirectly by public libc headers such as `<fcntl.h>`, `<sys/mman.h>`, `<setjmp.h>`, `<sys/syscall.h>`, `<math.h>`, `or related wrappers; consumers should include those public headers rather than this bits/` file directly.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `ia64; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
