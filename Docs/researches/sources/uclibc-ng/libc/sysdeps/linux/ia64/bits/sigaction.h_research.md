# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/bits/sigaction.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/bits/sigaction.h` defines ia64 `struct sigaction`, signal-action flags, and signal-mask operation constants. It is scoped to the `ia64` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `sa_handler`, `sa_sigaction`, `SA_NOCLDSTOP`, `SA_NOCLDWAIT`, `SA_SIGINFO`, `SA_ONSTACK`, `SA_RESTART`, `SA_NODEFER`, `SA_RESETHAND`, `SA_INTERRUPT`, `SA_NOMASK`, `SA_ONESHOT`, `SA_STACK`, `SIG_BLOCK. Important structures include sigaction. Visibility and alias directives include /* Some aliases for the SA_ constants.  */`.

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
