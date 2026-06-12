# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/bits/sigcontext.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/bits/sigcontext.h` defines the ia64 signal frame register context saved by the kernel. It is scoped to the `ia64` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `_BITS_SIGCONTEXT_H`, `__need_size_t`, `IA64_SC_FLAG_ONSTACK_BIT`, `IA64_SC_FLAG_IN_SYSCALL_BIT`, `IA64_SC_FLAG_FPH_VALID_BIT`, `IA64_SC_FLAG_ONSTACK`, `IA64_SC_FLAG_IN_SYSCALL`, `IA64_SC_FLAG_FPH_VALID. Important structures include ia64_fpreg`, `sigcontext`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

Direct dependencies visible in the file are `#include <stddef.h>`, `#include <bits/sigstack.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It is consumed indirectly by public libc headers such as `<fcntl.h>`, `<sys/mman.h>`, `<setjmp.h>`, `<sys/syscall.h>`, `<math.h>`, `or related wrappers; consumers should include those public headers rather than this bits/` file directly.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `ia64; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
