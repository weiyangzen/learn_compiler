# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/soft-fp.h

## Purpose

`soft-fp.h` is the common SPARC64 soft-fp control header that defines work bits, rounding modes, exception flags, classification constants, semiraw/canonical helpers, and public operation scaffolding.

## Important APIs and Data Structures

Visible declarations include macros `SOFT_FP_H`, `_FP_UNREACHABLE`, `_FP_STATIC_ASSERT`, `_FP_ZERO_INIT`, `_FP_WORKBITS`, `_FP_WORK_LSB`, `_FP_WORK_ROUND`, `_FP_WORK_GUARD`, `_FP_WORK_STICKY`, `FP_RND_NEAREST`, `FP_RND_ZERO`, `FP_RND_PINF`, `FP_RND_MINF`, `FP_ROUNDMODE`, `FP_EX_INVALID`, `FP_EX_OVERFLOW`, `FP_EX_UNDERFLOW`, `FP_EX_DIVZERO`, `and 38 more`, `types or tagged layouts UHWtype`, `layout`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are sfp-machine.h`, `endian.h`, `op-1.h`, `op-2.h`, `op-4.h`, `op-8.h`, `op-common.h`, `longlong.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the soft-fp operation framework visible to libc internals or applications; notable gates are `SOFT_FP_H`, `__BYTE_ORDER`, `_LIBC`, `(defined __GNUC__							\`, `((defined __GNUC__							\`, `__KERNEL__`, `FP_RND_NEAREST`, `FP_ROUNDMODE`, `FP_EX_INVALID`, `FP_EX_OVERFLOW`, and 28 more. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the SPARC64 Linux ABI, compiler preprocessing, and local include inputs `sfp-machine.h`, `endian.h`, `op-1.h`, `op-2.h`, `op-4.h`, `op-8.h`, `op-common.h`, `longlong.h. For public bits/ and sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng SPARC64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

The file centralizes soft-fp policy, so risks include inconsistent exception accumulation, wrong rounding mode selection, and macro expansion side effects across all included soft-fp operations.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
