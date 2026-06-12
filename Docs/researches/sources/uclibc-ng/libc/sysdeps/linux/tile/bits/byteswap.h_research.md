# Research: sources/uclibc-ng/libc/sysdeps/linux/tile/bits/byteswap.h

## Purpose

`bits/byteswap.h` provides Tile byte-swap macros for 16-, 32-, and 64-bit values.

## Important APIs and Data Structures

Visible declarations include macros `_BITS_BYTESWAP_H`, `__bswap_16`, `__bswap_32`, `__bswap_64`, `__bswap_constant_16`, `__bswap_constant_32`, `__bswap_constant_64`, `types or tagged layouts none detected`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are bits/types.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the constant and compiler-assisted byte swapping visible to libc internals or applications; notable gates are `!defined _BYTESWAP_H && !defined _NETINET_IN_H && !defined _ENDIAN_H`, `_BITS_BYTESWAP_H`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the Tile Linux ABI, compiler preprocessing, and local include inputs `bits/types.h`. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng Tile sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Risks are incorrect constant folding, double evaluation, or selecting an instruction unavailable to the configured compiler/architecture level.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
